# 1. Folder Structure — and why

## Top level: a monorepo split by *platform*, not by *product*

```
ente/
├── server/        Go backend ("museum") — one binary serves every app
├── web/           Next.js/TypeScript web apps (npm workspaces)
├── mobile/        Flutter apps (photos, auth, locker) + shared Dart packages
├── desktop/       Electron wrapper around the web photos app
├── cli/           Go CLI for exporting your data
├── rust/          Shared Rust core (crypto etc.) compiled for clients
├── apple/         Native Apple bits (extensions/widgets)
├── android/       Native Android bits
├── infra/         Ente's own hosted ops: Cloudflare workers, monitoring, staff tools
├── architecture/  Public explanation of the E2EE key hierarchy
├── docs/          The docs website (help.ente.com / self-hosting guide)
└── system-design/ (these notes)
```

**Why split by platform?** Each folder is one *toolchain*. `server/` needs Go,
`web/` needs Node, `mobile/` needs Flutter. Grouping by toolchain means one
CI job, one lockfile, one dependency graph per folder. Products (Photos, Auth,
Locker) cut *across* folders — Photos exists in `web/apps/photos`,
`mobile/apps/photos`, and as routes in `server/`.

Analogy: a restaurant organizes its staff by **station** (grill, pastry, bar),
not by **dish**. A burger dish touches the grill and the bar. Same here: the
"Photos" product touches server, web and mobile.

**Why one repo?** The API contract between client and server changes together.
A single PR can change a Go handler *and* the TypeScript caller. Encryption
formats must match byte-for-byte across Dart, TS, Rust and Go — one repo makes
that a single review.

---

## `server/` — the Go backend (layered architecture)

```
server/
├── cmd/museum/main.go   Entry point: load config, build every object, wire routes
├── ente/                DOMAIN TYPES: structs, enums, errors. No DB, no HTTP.
│   ├── access.go          roles: VIEWER / COLLABORATOR / ADMIN / OWNER
│   ├── jwt/jwt.go         JWT claim shapes & scopes
│   └── user.go, file.go, collection.go ...
├── pkg/
│   ├── api/             HTTP HANDLERS: parse request → call controller → JSON
│   ├── middleware/      Gin middleware: auth, rate limit, logging, public links
│   ├── controller/      BUSINESS LOGIC: rules, orchestration, authorization
│   │   ├── access/        reusable "can actor X touch resource Y?" checks
│   │   ├── authsession/   token lookup + cache
│   │   └── user/          login: OTT, SRP, 2FA, passkeys, JWT
│   ├── repo/            DATA ACCESS: SQL queries against Postgres
│   ├── external/        Clients for 3rd parties (Postmark email, Wasabi, Listmonk)
│   └── utils/           Helpers: auth headers, crypto, s3config, time
├── migrations/          Numbered SQL files: NNN_name.up.sql / .down.sql
├── configurations/      local.yaml, production.yaml defaults
├── config/              Self-hosting compose + example env
└── compose.yaml         Dev stack: museum + postgres + minio
```

### The dependency rule (this is the key idea)

Calls only flow **downward**:

```
  HTTP request
      │
      ▼
 ┌──────────────┐
 │ middleware/  │  "Who are you?"  sets X-Auth-User-ID
 └──────┬───────┘
        ▼
 ┌──────────────┐
 │ api/         │  "What do you want?" parse JSON, read user ID
 └──────┬───────┘
        ▼
 ┌──────────────┐
 │ controller/  │  "Are you allowed, and what are the rules?"
 └──────┬───────┘
        ▼
 ┌──────────────┐
 │ repo/        │  "Read/write rows"  (SQL only)
 └──────┬───────┘
        ▼
    Postgres

 ente/ types are imported by ALL layers (shared vocabulary)
```

Rules that follow:
1. `repo/` never imports `controller/` or `api/`.
2. `api/` handlers stay thin — no SQL, no business rules.
3. `ente/` imports nothing from `pkg/` (it's pure data).

**Why?** Each layer can be tested on its own, and a change in one place
(say, swapping a SQL query) can't ripple upward into HTTP code. Analogy: a
restaurant again — the waiter (api) takes the order, the chef (controller)
decides how to cook it, the pantry (repo) just hands over ingredients. The
pantry never walks up to a table.

Real example of a thin handler calling down — `server/pkg/api/collection.go`
handlers grab the user ID the middleware put in the header and pass it to the
controller; the controller does the permission check (see
[04-authorization.md](04-authorization.md)).

### Wiring: manual dependency injection in `main.go`

There's no DI framework. `main.go` builds every repo, then every controller
with those repos, then every handler with those controllers. Excerpt from
`server/cmd/museum/main.go:154-191`:

```go
db := setupDatabase()
...
userRepo := &repo.UserRepository{DB: db, SecretEncryptionKey: secretEncryptionKeyBytes, HashingKey: hashingKeyBytes, ...}
twoFactorRepo := &repo.TwoFactorRepository{DB: db, SecretEncryptionKey: secretEncryptionKeyBytes}
userAuthRepo := &repo.UserAuthRepository{DB: db}
```

Then route groups get middleware attached (`main.go:599-633`, shown in
[04-authorization.md](04-authorization.md)). It's a 1,600-line file, but it's
the single place that answers "what depends on what".

### Migrations

`server/migrations/` holds numbered pairs like `106_add_two_factor_used_codes.up.sql`
and `.down.sql`. Museum runs pending `up` migrations at startup. Numbers give a
total order so every environment ends with the same schema.

---

## `web/` — npm workspaces: apps + packages

```
web/
├── apps/        one deployable site each
│   ├── photos/  accounts/  auth/  locker/  albums/ (public links)
│   ├── cast/    payments/  share/  paste/  memories/ ...
└── packages/    shared libraries, imported as ente-base, ente-accounts, ...
    ├── base/      http headers, token storage, crypto wrappers, logging
    ├── accounts/  login/signup/2FA/passkey pages & services (shared by all apps)
    ├── gallery/   media/  utils/  wasm/ ...
```

**Why apps vs packages?** Every product needs login. Rather than copy it,
`packages/accounts` is written once and every app imports it. Apps are thin
shells that pick which packages to compose. Same pattern as the server's
layering: shared code sinks down, product-specific code stays up top.

## `mobile/` — same idea in Flutter

```
mobile/
├── apps/      photos/  auth/  locker/
└── packages/  shared Dart packages (crypto, network, UI ...)
```

## `infra/` — not needed to self-host

`infra/README.md` says it plainly: *"Additional services and tools used to
operate Ente's hosted infrastructure. They are not required to run or
self-host Ente."* It holds Cloudflare Workers, Caddy/Nginx configs,
Prometheus/Grafana, a DB backup job (`copycat-db`) and staff tooling. Keeping
it separate means self-hosters can ignore it entirely.

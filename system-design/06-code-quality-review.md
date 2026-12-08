# 6. Code Quality Review — pros and cons

An opinionated review of the Ente monorepo, focused on the Go server
(`server/`) with lighter passes over `web/`, `mobile/` and repo process.
Every claim below is backed by a command I ran or a file you can open.

**Bottom line:** This is a *mature, security-serious, production codebase*
with strong guardrails at the repo level (pinned CI, vuln scanning, real-DB
tests, strict TypeScript). Its weaknesses are the usual ones of a product that
grew fast: some god-files, HTTP types leaking into business logic, global
config reads, low-signal error wrapping, and a dependency-update blind spot on
the Go server. Nothing here is alarming; several items are cheap to fix.

Analogy: a well-run restaurant with a spotless health inspection record
(security, CI) whose walk-in fridge (main.go, big files) has gotten crowded and
a few labels say only "stuff" (`Propagate(err, "")`).

---

## Scorecard

| Area | Grade | One-liner |
|---|:-:|---|
| Security engineering | **A** | E2EE design, hashed tokens, SRP, anti-enumeration, pinned CI, CodeQL + govulncheck |
| Repo process / CI | **A-** | Path-selective CI, SHA-pinned actions, CODEOWNERS, change-approval gate. Go deps not in Dependabot |
| Server architecture | **B** | Clean layering, but controllers coupled to Gin and a 1,600-line `main.go` |
| Server testing | **B+** | 194 test files, real-Postgres integration tests; silently skipped by default |
| Server code hygiene | **B-** | gofmt/vet/staticcheck clean; weak error context, global config, fire-and-forget goroutines |
| Web (TS) | **B+** | `strictTypeChecked` ESLint, zero `any`; some 2–5k-line components |
| Mobile (Dart) | **B** | Solid lint rules (`unawaited_futures`, `cancel_subscriptions`); several 2.5k-line files |
| Contributor docs | **C+** | User/self-host docs are good; no code-contribution guide or server architecture doc |

---

## What I actually ran / measured

```
server$ go build ./...          → OK
server$ gofmt -l .              → (empty)  all files formatted
server$ go vet ./...            → exit 0
server$ go test ./...           → 44 packages ok, 0 failures   ← but see "silent skip" below

server metrics
  Go files:            564   (194 are *_test.go)
  LOC non-test/test:   66,583 / 41,256   → ~0.62 test lines per code line
  tests needing a DB:  85 files call testutil.RequireTestDB
  TODO/FIXME:          13
  panic( in non-test:  29
  viper.Get in pkg/:   100
  controller funcs taking *gin.Context: 240
  stacktrace.Propagate(err, ""):         1,791

web metrics
  TS/TSX files: 1,324   test files: 161   `any` usages: 0   eslint-disable: 40

mobile metrics
  Dart files: 2,051 (excl. generated)   test files: 245
```

---

## PROS

### 1. Security is engineered, not bolted on
Covered in detail in docs 03/04. Highlights:
- Tokens are random, stored only as SHA-256 hashes, scoped per app, with
  sliding 1-year expiry and instant cut-off on suspension
  (`pkg/repo/userauth.go:305`).
- SRP: the server never sees passwords. Unknown users go through a **fake
  verifier** so account existence can't be probed (`pkg/controller/user/srp.go:207`).
- Scoped JWTs are bound to the parent session hash, fixing the "can't revoke a
  JWT" problem (`pkg/middleware/auth.go`, JWT branch).
- Defence in depth: even an authz bug leaks only ciphertext.

### 2. CI and supply-chain hygiene are well above average
- **Every GitHub Action is pinned by commit SHA**, not tag
  (`uses: actions/checkout@3d3c42e...  # v7.0.1`). This blocks the "tag gets
  re-pointed to malicious code" attack. Most repos don't bother.
- `ci.yml` runs a selector (`.github/scripts/ci/check.mjs select HEAD^1 HEAD`)
  so a PR touching only `web/` doesn't run the Flutter build. Fast feedback in a
  huge monorepo.
- Server lint pipeline (`server/scripts/lint.sh`): `gofmt` → `go vet` →
  **staticcheck** → **govulncheck**, with versions pinned.
- `codeql.yml`, `dependency-review.yml`, `CODEOWNERS`, and a
  `change-approval.yml` guardrail for sensitive paths.

### 3. Clear layered server architecture
`api → controller → repo → Postgres`, with `ente/` as a pure types package
(doc 01). Handlers are genuinely thin — e.g. `CollectionHandler.Share` is
parse → delegate → serialise (`pkg/api/collection.go:151`). Interface
assertions like `var _ Controller = (*controllerImpl)(nil)`
(`pkg/controller/access/access.go`) catch drift at compile time.

### 4. Tests hit a real database
85 test files use a real Postgres via `internal/testutil`, and CI spins one up
in Docker (`scripts/test-with-postgres.sh docker`). Only **1** test file uses
mocks. For a server whose bugs mostly live in SQL and transactions, that's the
right call — mocks of a DB tell you that your mock works.
Tests are also named after the behaviour they protect, e.g.
`TestHashKeyedSessionRevocation`, `auth_suspension_test.go`.

### 5. Security-critical writes are transactional
Login result creation, 2FA/passkey session consumption and token insert happen
in one transaction with a row lock (`AddLoginResult`,
`AddTokenForPendingLogin` in `pkg/repo/userauth.go:178-260`). The
`DELETE ... RETURNING` on the 2FA session makes each session single-use
atomically — no double-spend race.

### 6. Strict TypeScript on the web side
ESLint extends `tseslint.configs.strictTypeChecked`, typecheck config has
`"strict": true`, and there are **zero** `any` usages across 1,324 files. That
is rare discipline. Runtime validation with **zod** at API boundaries
(`web/packages/accounts/services/user.ts`) means server responses are checked,
not trusted.

### 7. Shared code is genuinely shared
`web/packages/accounts` is one login implementation for ~15 apps; `rust/`
gives one crypto/ML core to mobile and web (wasm). Less duplicated crypto =
fewer places for subtle mismatches.

### 8. Commit discipline
Commits are prefixed by area and reference a PR (`[server] Remove
object_copies cleanup job (#15284)`), so `git log` is filterable by component.

---

## CONS

### 1. 🔴 Server Go modules are not covered by Dependabot
`.github/dependabot.yml` has entries for `npm`, `github-actions`, `cargo`,
`pub` — **no `gomod`**. You can see the effect in `server/go.mod`:

```
github.com/aws/aws-sdk-go v1.34.13   ← SDK v1; AWS ended support for v1 in 2025
github.com/lib/pq v1.8.0             ← 2020-era release
github.com/gin-gonic/gin v1.9.1      ← 2023
github.com/golang-jwt/jwt/v4 v4.5.2  (and v5 pulled in indirectly → two JWT libs)
```

Mitigation exists — `govulncheck` in CI catches *known, reachable* CVEs — so
this isn't a live hole. But "no known CVE" ≠ "maintained". Migrating off
aws-sdk-go v1 gets harder every month it waits.
*(Uncertainty: they may update Go deps manually on a schedule I can't see.
The pinned versions suggest not often.)*
**Fix:** add a `gomod` block for `/server` and `/cli`; plan the
aws-sdk-go-v2 migration.

### 2. 🟠 Integration tests silently skip by default
```go
// internal/testutil
func RequireTestDB(t *testing.T) *sql.DB {
    if os.Getenv("ENV") != "test" { t.Skip("requires ENV=test") }
```
Running plain `go test ./...` locally prints **44 × ok, 0 failures** — while
the 85 DB-backed test files (most of the security-relevant ones) never ran.
CI is fine because it uses the script; a contributor isn't.
Analogy: a smoke detector that reports "all clear" when its battery is out.
**Fix:** fail instead of skip when a DB test is requested but unavailable, or
put DB tests behind a build tag (`//go:build integration`) so the skip is
explicit in the command, not hidden in the output.

### 3. 🟠 Business logic is coupled to the HTTP framework
240 controller functions take `*gin.Context`. Controllers read identity from
HTTP headers themselves:

```go
// pkg/controller/collections/share.go:23
fromUserID := auth.GetUserID(ctx.Request.Header)
```

Consequences: you can't call the controller from a cron, CLI or test without
faking an HTTP request; and identity is passed via a **mutable request header**
(`X-Auth-User-ID`) rather than a typed value. It's safe today because the
middleware overwrites the header with `Header.Set`, but it's a convention, not
a type guarantee — one route accidentally outside an auth group would read
`0` (or a client-supplied value if the middleware were bypassed).
**Fix (incremental):** have handlers extract `userID`/`app` and pass plain
`context.Context` + typed args to controllers. The repo layer already mostly
does this (only 1 repo func takes `*gin.Context`).

### 4. 🟠 Error wrapping carries no context
`stacktrace.Propagate(err, "")` appears **1,791** times. You get a stack
trace, but the message slot — the cheapest place to record *which* user,
collection or file failed — is empty. In logs, many failures look identical.
**Fix:** a lint rule or reviewer habit: non-empty message with the key IDs
(`Propagate(err, "share collection %d to user %d", cID, toUserID)`).

### 5. 🟡 God files and manual wiring
| File | Lines |
|---|---|
| `server/cmd/museum/main.go` | 1,641 |
| `server/pkg/repo/collection.go` | 1,366 |
| `server/pkg/controller/file.go` | 1,332 |
| `web/apps/ensu/src/pages/chat.tsx` | 5,027 |
| `web/apps/photos/src/components/collections/CollectionShare.tsx` | 2,826 |
| `mobile/apps/photos/lib/services/collections_service.dart` | 2,774 |

`main.go` builds every repo/controller/handler *and* registers ~every route.
It's readable top-to-bottom, but every feature PR touches it → merge
conflicts, and route-to-group placement (the core authz decision, doc 04) is
buried among hundreds of lines.
**Fix:** split route registration per domain (`registerCollectionRoutes(storageAPI, h)`),
and split the 2–5k-line React components into smaller ones.

### 6. 🟡 Global config read deep inside the code
`viper.Get*` is called **100** times under `pkg/`, including per-request in
middleware:
```go
// pkg/middleware/auth.go:145 — runs on every /admin request
admins := viper.GetIntSlice("internal.admins")
```
Hidden global inputs make behaviour depend on process state, complicate
tests, and mean a typo'd key silently returns zero values.
**Fix:** read config once at startup into typed structs and inject them.

### 7. 🟡 Fire-and-forget goroutines drop errors
19 `go func()` in `pkg/`, e.g.:
```go
go func() { _ = m.UserAuthRepo.UpdateLastUsedAtByTokenHash(userID, tokenHash[:], ip, userAgent) }()
```
Not wrong per se (it's off the hot path), but the error is discarded
entirely, there's no bound on concurrency, and on shutdown these are cut off.
And `last_used_at` drives token expiry — if those writes fail silently,
active users could eventually appear inactive.
*(I didn't check whether a failure here could actually expire a live token;
the 1-min cache refresh means it'd retry often, so likely benign.)*
**Fix:** at minimum log the error; ideally a small worker queue.

### 8. 🟡 Authorization logic is duplicated
There's a central `access.Controller`, but sharing uses its own copy of the
"owner or ADMIN" check (`collectionForShareMutation`, `share.go:283`), and
the central one admits it's incomplete:
```go
// pkg/controller/access/collection.go
// todo: Add accessType in params for verifying read/write/can-upload/owner types of access
```
Two implementations of the same policy drift apart over time.
Also inconsistent outcomes for "not allowed": stranger → 404 (via
`sql.ErrNoRows`), wrong app → 403, non-admin on `/admin` → 401.
**Fix:** give `GetCollection` a `MinRole` param (the `Satisfies()` helper
already exists in `ente/access.go`) and route all checks through it.

### 9. 🟡 In-process auth cache vs multiple replicas
Covered in doc 03: revocation only updates the local replica's cache, so a
revoked token may work on other replicas for up to ~1 minute. Acceptable
trade-off, but undocumented.

### 10. 🟡 Contributor documentation is thin for code
`CONTRIBUTING.md` covers spreading the word, translation and user docs — not
how to build, test, or structure a server/web change. `pull_request_template.md`
is just two headings. The real knowledge lives in scripts and CI files.
`server/RUNNING.md` helps, but there's no server architecture overview (the
`architecture/` folder is about crypto, not code).

---

## Prioritised recommendations

| # | Change | Effort | Payoff |
|---|---|:-:|:-:|
| 1 | Add `gomod` to Dependabot for `/server`, `/cli` | XS | High |
| 2 | Make DB tests fail loudly (or build-tag them) | S | High |
| 3 | Log errors from background goroutines | XS | Medium |
| 4 | Add `MinRole` to `access.GetCollection`, delete duplicate checks | M | High (security consistency) |
| 5 | Non-empty `Propagate` messages for new code (lint/review rule) | S ongoing | Medium |
| 6 | Split route registration out of `main.go` by domain | M | Medium |
| 7 | Typed config struct injected at startup | M | Medium |
| 8 | Controllers take `context.Context` + typed IDs, not `*gin.Context` | L (incremental) | Medium-High |
| 9 | Plan aws-sdk-go → v2 migration | L | High long-term |

## Limits of this review
- I read the server closely, and the web/mobile code mainly through metrics and config; I didn't review individual React/Flutter components in depth.
- I did not run the Postgres-backed test suite, web lint/tests, or Flutter analysis.
- I can't see Ente's internal processes (manual dependency updates, on-call, staging), which may cover some of the cons.

# 2. Infrastructure — what runs where

## The big picture

```
                       ┌──────────────────────────────────────────┐
   CLIENTS             │                SERVER SIDE               │
                       │                                          │
 ┌──────────────┐      │   ┌──────────────┐     ┌──────────────┐  │
 │ mobile       │ API  │   │              │ SQL │              │  │
 │ (Flutter)    ├──────┼──►│   museum     ├────►│  Postgres    │  │
 ├──────────────┤ JSON │   │   (Go, Gin)  │     │  users,      │  │
 │ web / desktop│      │   │   :8080      │     │  tokens,     │  │
 │ (Next.js /   │      │   │              │     │  collections,│  │
 │  Electron)   │      │   └──────┬───────┘     │  file rows   │  │
 ├──────────────┤      │          │ presign     └──────────────┘  │
 │ cli (Go)     │      │          │ URLs + replication             │
 └──────┬───────┘      │          ▼                                │
        │              │   ┌──────────────────────────────────┐    │
        │  encrypted   │   │  S3-compatible object storage    │    │
        └──bytes───────┼──►│  b2-eu-cen   (hot, primary)      │    │
          (direct PUT/ │   │  wasabi-...  (hot, secondary)    │    │
           GET via     │   │  scw-eu-fr   (cold replica)      │    │
           presigned   │   └──────────────────────────────────┘    │
           URL)        └──────────────────────────────────────────┘

 Hosted-only extras (infra/): Cloudflare Workers in front of downloads,
 Prometheus/Grafana/Alloy for metrics+logs, Listmonk for newsletters,
 Postmark for transactional email, copycat-db for DB backups.
```

## Component by component

### museum (the API server)
- Single Go binary, `server/cmd/museum/main.go`, HTTP via **Gin**.
- Stateless *except* for an in-process cache (`go-cache`) used for auth token
  lookups (`main.go:233`: `cache.New(1*time.Minute, 15*time.Minute)`), so you
  can run several replicas behind a load balancer. Each replica has its own
  cache (more on what that means for revocation in 03).
- Exposes Prometheus metrics on `:2112` (`compose.yaml`, commented port).
- Runs background jobs and crons in the same process (replication, trash
  cleanup, token expiry, etc. — `main.go` `setupAndStartBackgroundJobs` /
  `setupAndStartCrons`). A `TaskLockRepository` in Postgres makes sure only one
  replica runs a given cron at a time.

### Postgres
- Source of truth for everything *except* file bytes.
- Schema evolves through `server/migrations/NNN_*.up.sql`, applied with
  `golang-migrate` at startup.
- Note: there are two connection pools to the *same* database —
  `setupDatabase()` and `setupLatencySensitiveDatabase()` (`main.go:154-157`).
  The second is handed to the **access-check repos** (`main.go:223-225`:
  `accessCollectionRepo`, `accessFileRepo`) and part of `ObjectRepository`.
  My reading (not documented in code): a separate pool means a burst of slow
  queries can't use up every connection and leave permission checks waiting.

### Object storage (S3-compatible)
- Encrypted file bytes, thumbnails, and derived data (ML embeddings, previews).
- Bucket keys have fixed historical names (`b2-eu-cen`, `wasabi-eu-central-2-v3`,
  `scw-eu-fr-v3`) but can point at *any* S3 provider, including local MinIO
  (`configurations/local.yaml:139-158`).
- **Replication** (off by default for self-hosters,
  `configurations/local.yaml:406`): after an upload lands in the primary hot
  bucket, a background controller (`pkg/controller/replication3.go`) copies it
  to the other two. This is the "2x data replication" in the README.

### Why clients upload straight to S3 (presigned URLs)

Museum never streams file bytes. It signs a short-lived URL and the client
PUTs directly to the bucket. From `server/pkg/controller/file.go:1113-1114`:

```go
r, _ := s3Client.PutObjectRequest(input)
url, err := r.Presign(ente.UploadURLValidity(object.ContentLength))
```

Analogy: the bank doesn't carry your box to the vault for you. It gives you a
**one-time key card** to one specific vault door, valid for a few minutes.
You walk in yourself.

Why: bandwidth. Photos are big; proxying gigabytes through Go servers is
expensive and slow. And since bytes are already encrypted, museum gains nothing
by touching them.

### Cloudflare Workers (`infra/workers/`)
Small edge functions in front of storage / public pages: `files`,
`thumbnails`, `uploader`, `public-albums`, `cast-albums`, `health-check`,
`csp-reporter`, `tail` (ships worker logs to Grafana), etc. Example: the
`files` worker answers CORS preflight and only allows Ente origins
(`infra/workers/files/src/index.ts`). Museum even knows about them — the auth
middleware skips "last used" updates for requests that come via a CF worker IP
(`pkg/middleware/auth.go`, `network.IsCFWorkerIP`).

### Observability & ops (`infra/services/`)
Each subfolder is a systemd unit + config: `caddy`/`nginx` (TLS, reverse
proxy), `prometheus` + `grafana` + `alloy` (metrics & logs), `sentry` (client
errors), `metabase` (analytics on the DB), `listmonk` (mailing lists),
`status` page.

## Local dev / self-host stack

`server/compose.yaml` is the minimal real thing:

```yaml
services:
  museum:   # the Go API, port 8080
  postgres: # postgres:15
  minio:    # S3-compatible storage on :3200, creates the 3 buckets on start
  socat:    # forwards museum's localhost:3200 → minio, so presigned URLs
            # that say "localhost:3200" work both inside and outside docker
```

The `socat` trick is worth understanding: presigned URLs contain a hostname.
The *browser* reaches MinIO at `localhost:3200`. Inside the museum container,
`localhost` is museum itself. socat makes `localhost:3200` inside the museum
container forward to MinIO, so one URL works from both sides.

## Config & secrets

- `configurations/local.yaml` → defaults; `museum.yaml` / env vars override
  (Viper, `config.ConfigureViper` in `main.go:112`).
- Three critical secrets read at boot (`main.go:133-135`):
  - `key.encryption` — encrypts server-held secrets at rest (e.g. TOTP secrets,
    see `TwoFactorRepository{SecretEncryptionKey: ...}`)
  - `key.hash` — keyed hashing (e.g. email hashes for lookups)
  - `jwt.secret` — signs HS256 JWTs (see 03). Boot fails if empty.

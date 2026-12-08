# 5. One request, traced end to end

**Scenario:** Alice (user 1580) shares album 77 with bob@example.com as a
VIEWER, from the Photos web app. Debugger-style: what each layer reads, what it
decides, and the state it passes on.

## 0. Client builds the request

Before sending, Alice's client:
1. Looks up Bob's **public key** (separate API call).
2. Encrypts album 77's `collectionKey` to Bob's public key → `encryptedKey`.
3. Sends:

```http
POST /collections/share
X-Auth-Token: YXV0aC10b2tlbi4uLg==
X-Client-Package: io.ente.photos.web
Content-Type: application/json

{"collectionID": 77, "email": "bob@example.com", "encryptedKey": "<sealed box>", "role": "VIEWER"}
```

Headers come from `authenticatedRequestHeaders()` in `web/packages/base/http.ts`.

## 1. Global middleware chain (every request) — `main.go:584-597`

Applied in this order, before any route group:

| # | Middleware | What it does here | State after |
|---|---|---|---|
| 1 | `RequestMetrics` | starts a latency timer | timer running |
| 2 | `requestid.New` | assigns `req_id` | `req_id = "srv-abc123"` |
| 3 | `cors()` | adds CORS headers | — |
| 4 | `GlobalRateLimiter` | global request budget | allowed |
| 5 | `LimitRequestBody` | caps body size | body OK |
| 6 | `Logger` | logs request, tagged with req_id | — |
| 7 | `cacheHeaders`, `gzip` | response headers/compression | — |
| 8 | `PanicRecover` | turns a panic into a 500 instead of killing the server | — |

## 2. Route group middleware — route is on `storageAPI` (`main.go:823`)

`storageAPI` = `privateAPI` + `RejectAuthApp`, so three more run:

**2a. `TokenAuthMiddleware(nil)`** (`pkg/middleware/auth.go:31`)
```
token      = "YXV0aC10b2tlbi4uLg=="
app        = GetApp(c) → X-Client-Package doesn't start with io.ente.auth / io.ente.locker → "photos"
tokenHash  = sha256(token) = 9f3a...
Authenticate("photos:9f3a...")
   cache miss → SQL: tokens JOIN users WHERE token_hash=9f3a AND app='photos'
                     AND is_deleted=false AND is_suspended=false
   → user_id = 1580, is_expired = false
   cache.Add(...)  ; go UpdateLastUsedAt(...)
SET header  X-Auth-User-ID = "1580"
SET context auth.app       = photos
```
Fail cases: no token → 401 "missing token"; no row → 401 "invalid token";
idle > 365 days → 401 "token expired".

**2b. `APIRateLimitForUserMiddleware`** — per-user budget, keyed on user 1580.
(This is why auth must run *before* it — the comment in `main.go:617` says so
for the family group.)

**2c. `RejectAuthApp`** — `app == photos`, not `auth` → pass.

## 3. Handler — `pkg/api/collection.go:151`

```go
func (h *CollectionHandler) Share(c *gin.Context) {
    var request ente.AlterShareRequest
    if err := handler.BindJSON(c, &request); err != nil { handler.Error(c, err); return }   // 400 on bad JSON
    resp, err := h.Controller.Share(c, request)
    if err != nil { handler.Error(c, err); return }
    c.JSON(http.StatusOK, gin.H{"sharees": resp})
}
```
```
request = {CollectionID: 77, Email: "bob@example.com", EncryptedKey: "...", Role: &VIEWER}
```
Thin, as promised: parse, delegate, serialise. No rules here.

## 4. Controller — `pkg/controller/collections/share.go:22`

```
fromUserID = auth.GetUserID(header) = 1580              ← from step 2a, never from the body
validateSealedCollectionKey(encryptedKey)              ✓ well-formed sealed box
role = VIEWER

collectionForShareMutation(77, 1580):
    collection = getCollectionForApp(77)  → {id:77, owner:1580, app:"photos", type:"album"}
    1580 == owner 1580 → return collection             ✓ (if Alice were a sharee, she'd need ADMIN)

collection.AllowParticipantSharing(VIEWER)             ✓ (type != "uncategorized")
toUserID = UserLookup.LookupUserID(1580, "bob@example.com") → 2222
validateShareRecipient(1580, owner 1580, 2222)         ✓ (not sharing with self/owner)
```

Note on **trust**: the user ID used for *every* check comes from the
middleware-set header, not the JSON body. A client can't claim to be someone
else by editing the payload. (The middleware *overwrites* `X-Auth-User-ID`
with `Header.Set`, so a client-supplied value of that header is clobbered.)

## 5. Repository — writes to Postgres

```
CollectionRepo.Share(77, owner=1580, to=2222, encryptedKey, VIEWER, now)
  → row in collection_shares(collection_id=77, to_user_id=2222, role_type='VIEWER',
                             encrypted_key=<sealed box>, is_deleted=false)
```

Then, because `collection.App == "photos"`, a goroutine sends Bob a push
notification (`PushCtrl.NotifyAlbumShare`), and the controller returns the
updated sharee list.

## 6. Response travels back up

```
controller → []CollectionUser
handler    → 200 {"sharees": [...]}
Logger     → logs status + latency with req_id
Metrics    → records histogram for the sanitized URL
```

## 7. Later: Bob syncs and opens the album

```
Bob's client → GET /collections/v2?sinceTime=...   X-Auth-Token: <Bob's token>   (main.go:821)
  TokenAuthMiddleware → X-Auth-User-ID = 2222
  CollectionHandler.GetV2 → Controller.GetSharedWith(2222, ...)
     SQL joins collection_shares and selects collection_shares.encrypted_key
     (pkg/repo/collection.go:263) → album 77 with Bob's own sealed copy of the key
Bob's client decrypts encrypted_key with his privateKey → collectionKey
             → decrypts each fileKey → decrypts each file
```

Fetching one album by ID (`GET /collections/77`) goes through
`access.GetCollection(77, actor=2222)`: 2222 isn't the owner, so it looks up
the share row → VIEWER, checks the app matches and it isn't deleted, then
allows it.

## The whole picture in one diagram

```
 Client ─HTTP─► [global mw: reqid, cors, ratelimit, body limit, log, recover]
                     │
                     ▼
               [group mw: TokenAuth → X-Auth-User-ID, per-user ratelimit, RejectAuthApp]   ← LAYER 1 AUTHZ
                     │
                     ▼
               api/collection.go  Share()          parse JSON
                     │
                     ▼
               controller/collections/share.go     owner/ADMIN check, recipient lookup   ← LAYER 2 AUTHZ
                     │
                     ▼
               repo/collection.go                  INSERT collection_shares
                     │
                     ▼
                  Postgres
```

## Try it yourself

1. In `server/`, run `docker compose up` (uses `compose.yaml`).
2. Sign up via the web app pointed at `localhost:8080`, then in a terminal:
   `curl -i localhost:8080/collections/77 -H 'X-Auth-Token: wrong'` → expect
   `401 {"error":"invalid token"}`. That's step 2a failing.
3. Read the tests — they're executable traces:
   - `pkg/controller/authsession/controller_test.go` — cache hit/miss/revoke
   - `pkg/middleware/auth_test.go`, `auth_suspension_test.go`
   - `pkg/controller/collections/collection_test.go` — owner vs sharee access
4. Exercise: find a route on `publicAPI` in `main.go` and explain in one
   sentence why it's safe to be unauthenticated. Then find one on `storageAPI`
   and say what would break if it moved to `publicAPI`.

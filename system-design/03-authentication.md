# 3. Authentication — "who are you?"

## Mental model first

Ente has **two separate secrets** and it's important not to mix them up:

| Secret | Who knows it | What it does |
|---|---|---|
| Your **password** | only you (server never sees it — SRP) | derives the key that unlocks your `masterKey` → decrypts your data |
| Your **auth token** | your device + a SHA-256 *hash* of it on the server | lets museum know which user is calling |

Analogy: the **password** is the key to your padlock; the **token** is your
building ID badge. The bank checks your badge at every door, but it has never
seen your padlock key.

## Entry points (all on `publicAPI`, no token needed)

From `server/cmd/museum/main.go:751-773`:

```go
publicAPI.POST("/users/ott", userHandler.SendOTT)                 // email me a code
publicAPI.POST("/users/verify-email", userHandler.VerifyEmail)    // here's the code
publicAPI.GET("/users/srp/attributes", userHandler.GetSRPAttributes)
publicAPI.POST("/users/srp/create-session", userHandler.CreateSRPSession)
publicAPI.POST("/users/srp/verify-session", userHandler.VerifySRPSession)
publicAPI.POST("/users/two-factor/verify", userHandler.VerifyTwoFactor)
publicAPI.POST("/users/two-factor/passkeys/begin", ...)
publicAPI.POST("/users/two-factor/passkeys/finish", ...)
```

There are **two first factors** — email OTT or SRP password — and both funnel
into the same function, `onVerificationSuccess`. Then an optional **second
factor** (TOTP or passkey).

## Flow diagram (written as a decision sequence)

```
           ┌─────────────── first factor ────────────────┐
           │                                             │
   (A) Email OTT                                 (B) SRP password
   POST /users/ott  → code emailed               GET  /srp/attributes (salt, params)
   POST /users/verify-email {email, ott}         POST /srp/create-session {A}  → {B}
           │                                     POST /srp/verify-session {M1} → checks M1
           │                                             │
           └──────────────► onVerificationSuccess ◄──────┘
                         (pkg/controller/user/userauth.go:611)
                                     │
             ┌───────────────────────┼───────────────────────────┐
             │                       │                           │
   user has passkey or 2FA?   no key attributes yet?      normal user
             │                (brand-new signup)                 │
             ▼                       ▼                           ▼
   return SESSION ID only     return plaintext token     return token ENCRYPTED
   (no token yet), valid       (client still has to      to user's public key
   10 min                      set up keys)              ("encryptedToken")
             │
             ▼
   POST /users/two-factor/verify {sessionID, totp}
   or passkey ceremony via accounts app
             │
             ▼
   token issued (same encrypted form)
```

### Step: SRP — why the server never sees your password

SRP (Secure Remote Password) is a protocol where client and server each prove
they know the same *verifier-derived* value without the password ever being
sent. Analogy: two people check they have the same secret recipe by each
baking a cake from it and comparing cakes — the recipe itself never crosses
the table.

`server/pkg/controller/user/srp.go:204-234` (trimmed):

```go
func (c *UserController) VerifySRPSession(context *gin.Context, req ente.VerifySRPSessionRequest) (...) {
    srpAuthEntity, err := c.UserAuthRepo.GetSRPAuthEntityBySRPUserID(context, req.SRPUserID)
    if err != nil {
        if errors.Is(err, sql.ErrNoRows) {
            // Unknown user: still run verification against a FAKE verifier.
            _, verifyErr := c.verifySRPSession(context, req.SRPUserID, FakeVerifier, req.SessionID, req.SRPM1)
            return nil, verifyErr
        }
        ...
    }
    srpM2, err := c.verifySRPSession(context, srpAuthEntity.SRPUserID, srpAuthEntity.Verifier, req.SessionID, req.SRPM1)
    ...
    if *user.IsEmailMFAEnabled { return nil, /* 409 EMAIL_MFA_ENABLED */ }
    verResponse, err := c.onVerificationSuccess(context, user.Email, nil, srpAuthEntity)
    verResponse.SrpM2 = srpM2   // server's proof back to the client
```

Two things worth noticing:
1. **Fake verifier for unknown users.** Unknown and known accounts take the
   same code path, so an attacker can't learn "does this email have an
   account?" from timing or error shape. (Same idea as
   `shouldSwallowSendOTTDisclosureError` on the OTT path.)
2. **Email MFA override.** If the user turned on "email verification on login",
   a correct password alone is refused; they must go through the OTT path too.

### Step: `onVerificationSuccess` — deciding what to hand back

`server/pkg/controller/user/userauth.go:611-719`, the important branches:

```go
// 1. Unknown email → create the user (unless registration is disabled)
userID, err := c.UserRepo.GetUserIDWithEmailUnrestricted(email)
if errors.Is(err, sql.ErrNoRows) {
    if viper.GetBool("internal.disable-registration") { return ..., ente.ErrPermissionDenied }
    userID, _, err = c.createUser(context, email, source)
}

// 2. Second factor configured → give out a short-lived session ID, NOT a token
if hasPasskeys || isTwoFactorEnabled {
    err = c.UserAuthRepo.AddLoginResult(..., passKeySessionID, twoFactorSessionID,
          time.Microseconds()+TwoFactorValidityDurationInMicroSeconds, isSRPLogin)
}
if isTwoFactorEnabled { return ente.EmailAuthorizationResponse{ID: userID, TwoFactorSessionID: twoFactorSessionID}, nil }

// 3. Normal case → random token, encrypted to the user's public key
token := generateAuthToken()
encryptedToken, err = crypto.GetEncryptedToken(token, keyAttributes.PublicKey)
err = c.UserAuthRepo.AddLoginResult(context, userID, srpAuth, keyAttributes, app, token, ip, userAgent, ...)
err = c.notifyLogin(...)   // "new login" email
return ente.EmailAuthorizationResponse{ID: userID, KeyAttributes: keyAttributes, EncryptedToken: encryptedToken}
```

`TwoFactorValidityDurationInMicroSeconds = 10 * 60 * 1000000` → 10 minutes
(`pkg/controller/user/user.go:90`).

**Why encrypt the token to your public key?** (`crypto.GetEncryptedToken`, a
libsodium *sealed box*, `pkg/utils/crypto/crypto.go:101`.) Only a client that
can decrypt your `privateKey` — which requires your `masterKey`, which requires
your **password** — can read the token. So passing the *email* step alone
(e.g. someone with access to your inbox) gets them an encrypted blob they
can't use. The token is bound to knowing the password even on the OTT path.

## What the token is and how it's stored

```go
// pkg/controller/user/userauth.go:721
func generateAuthToken() string {
    payload := append([]byte("auth-token"), auth.GenerateRandomBytes(TokenLength)...)  // TokenLength = 32
    return base64.URLEncoding.EncodeToString(payload)
}
```

- It's **opaque random bytes**, not a JWT. Meaningless on its own; the server
  has to look it up.
- The DB stores **`sha256(token)`**, not the token (`auth.HashToken`,
  `pkg/utils/auth/auth.go`). A DB leak doesn't hand out working tokens — same
  reason you hash passwords. Historically tokens were plaintext; a startup job
  `userAuthRepo.MigratePlaintextTokens` (`main.go:1181`) wipes the old column.
- Each token row is tied to an **app** (`photos` / `auth` / `locker`). A Photos
  token doesn't work against the Auth app and vice versa.

## Checking the token on every request

The client sends it as a header (`web/packages/base/http.ts`):

```ts
export const authenticatedRequestHeaders = async () => ({
    "X-Auth-Token": await ensureAuthToken(),
    "X-Client-Package": clientPackageName,   // tells server which app → token's app
});
```

The server side, `server/pkg/middleware/auth.go:31` (trimmed to the plain-token path):

```go
func (m *AuthMiddleware) TokenAuthMiddleware(jwtClaimScope *jwt.ClaimScope) gin.HandlerFunc {
    return func(c *gin.Context) {
        token := auth.GetToken(c)                 // X-Auth-Token header, or ?token=
        if token == "" { c.AbortWithStatusJSON(401, gin.H{"error": "missing token"}); return }
        app := auth.GetApp(c)                     // from X-Client-Package
        tokenHash := auth.HashToken(token)
        userID, expired, cached, err = authsession.Authenticate(m.UserAuthRepo, m.Cache, tokenHash[:], app)
        if err == sql.ErrNoRows -> 401 "invalid token"
        if expired              -> 401 "token expired"
        if !cached { go UpdateLastUsedAtByTokenHash(...) }   // async, off the hot path

        c.Request.Header.Set("X-Auth-User-ID", strconv.FormatInt(userID, 10))   // ← identity handed down
        c.Set(auth.AppContextKey, app)
        c.Next()
    }
}
```

And the lookup with cache, `server/pkg/controller/authsession/controller.go:16`:

```go
func Authenticate(repo, authCache, tokenHash []byte, app ente.App) (userID int64, expired, cached bool, err error) {
    cacheKey := string(app) + ":" + string(tokenHash)
    for {
        if value, ok := authCache.Get(cacheKey); ok {
            entry := value.(cacheEntry)
            if entry.revoked { return 0, false, false, sql.ErrNoRows }
            return entry.userID, false, true, nil           // cache hit
        }
        userID, expired, err = repo.GetUserIDWithTokenHash(tokenHash, app)  // DB
        if err != nil || expired { return }
        if err = authCache.Add(cacheKey, cacheEntry{userID: userID}, cache.DefaultExpiration); err == nil { return }
        // Add failed = someone else inserted concurrently → loop and read theirs
    }
}
```

The SQL (`pkg/repo/userauth.go:305`) also enforces two rules in one go:

```sql
SELECT t.user_id,
       CASE WHEN last_used_at < now - 365 days THEN true ELSE false END AS is_expired
FROM tokens t JOIN users u ON u.user_id = t.user_id
WHERE token_hash = $1 AND app = $2 AND is_deleted = false AND u.is_suspended = false
```

→ tokens **expire after 1 year of inactivity** (sliding, not fixed), and a
**suspended user's** tokens stop matching instantly.

### Trace: two requests with the same token

```
Request 1 (cold cache)
  token = "YXV0aC10b2tlbi..."            app = photos
  tokenHash = sha256(token) = 9f3a...
  cache.Get("photos:9f3a...")  → miss
  DB → user_id=1580, is_expired=false
  cache.Add("photos:9f3a...", {userID:1580})       TTL 1 min
  cached=false → spawn goroutine: UPDATE last_used_at
  header X-Auth-User-ID = "1580"  → next handler

Request 2 (40s later)
  cache.Get("photos:9f3a...")  → hit {userID:1580, revoked:false}
  cached=true → skip last_used update
  header X-Auth-User-ID = "1580"  → next handler      (no DB query at all)
```

### Logout / revoke

`RemoveAllOtherTokens`, `TerminateSession` mark tokens deleted in the DB and
call `authsession.MarkRevoked`, which writes `{revoked:true}` into the cache so
a cached "valid" entry is overridden immediately.

> **Uncertainty / caveat:** that cache is **in-process** (one per museum
> replica). `MarkRevoked` only updates the replica that handled the logout.
> Another replica holding a cached "valid" entry would keep accepting the token
> until its entry expires — at most ~1 minute (`cache.New(1*time.Minute, ...)`).
> I didn't find a cross-replica invalidation mechanism; if one exists I missed
> it. For most threat models a ≤1 min window is an accepted trade-off.

## Second token type: scoped JWTs

Some web apps (accounts, payments, family) run on different origins and should
**not** receive your full-power token. They get a **short-lived, scoped JWT**
instead. `server/ente/jwt/jwt.go`:

```go
const (
    PAYMENT        ClaimScope = "PAYMENT"
    FAMILIES       ClaimScope = "FAMILIES"
    ACCOUNTS       ClaimScope = "ACCOUNTS"
    DELETE_ACCOUNT ClaimScope = "DELETE_ACCOUNT"
    RestoreAccount ClaimScope = "RestoreAccount"
)
type WebCommonJWTClaim struct {
    UserID           int64
    ExpiryTime       int64
    ClaimScope       *ClaimScope
    SessionTokenHash []byte   // ← ties the JWT to the parent login session
    SessionApp       string
}
```

Issued in `pkg/controller/user/jwt.go:33` — HS256 signed with `jwt.secret`,
valid **1 day**, or **30 minutes** for `ACCOUNTS` scope.

Validation (JWT branch of `TokenAuthMiddleware`) does three checks:
1. Signature + expiry + **scope matches the route group** (`ValidateJWTToken`
   rejects a PAYMENT JWT on an ACCOUNTS route).
2. The embedded `SessionTokenHash` is looked up with the **same
   `authsession.Authenticate`** as a normal token.
3. That session's user equals the JWT's user.

Why #2 matters: a plain JWT can't be revoked before expiry — that's the
classic JWT weakness. By embedding the parent session's hash, **logging out the
parent session kills every JWT derived from it**. Analogy: a visitor pass that
is only valid while the employee who signed you in is still in the building.

`TokenOrJWTAuthMiddleware` (`auth.go:98`) picks the branch by a cheap
heuristic: tokens with a `.` are JWTs (header.payload.signature), others are
opaque tokens.

## Other credential types (non-user)

| Credential | Who uses it | Middleware | What it puts in the request context |
|---|---|---|---|
| `X-Auth-Access-Token` (+ JWT after link password) | anyone with a public album link | `pkg/middleware/collection_link.go` | `auth.PublicAccessKey` → which collection |
| `X-Auth-Access-Token` on `/file-link/*` | single-file share links | `pkg/middleware/file_link.go` | `auth.FileLinkAccessKey` → which file |
| access token on `/public-memory/*` | shared "memories" | `pkg/middleware/memory_share.go` | `auth.MemoryShareAccessKey` |
| `X-Cast-Access-Token` | TV / Chromecast device | `pkg/middleware/cast_auth.go` | `auth.CastContext` → collection + caster |

Each one resolves the token to a *scoped context* (a collection, a file, a
cast session) rather than a user. The public-link middleware also enforces
link-level rules: disabled link → 410, owner's subscription expired → 410,
device limit, expiry, password-protected links.

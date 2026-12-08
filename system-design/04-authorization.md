# 4. Authorization — "what are you allowed to do?"

Authentication ends with one fact: `X-Auth-User-ID = 1580`. Everything after
that is authorization, done in **two layers**:

```
Layer 1: ROUTE GROUP middleware   — coarse: "can this kind of caller hit this kind of URL?"
         decided by WHICH GROUP a route is registered on in main.go
Layer 2: CONTROLLER checks        — fine: "can user 1580 touch collection 77 / file 9001?"
         decided by ownership + share role, looked up in Postgres
```

Analogy: an office building. Layer 1 is the **badge reader on each floor**
(staff floor, admin floor, visitor lobby). Layer 2 is the **lock on each
individual filing cabinet** — being on the right floor doesn't mean you can
open *every* cabinet there.

---

## Layer 1: route groups (`server/cmd/museum/main.go:599-633`)

```go
publicAPI := server.Group("/")
publicAPI.Use(rateLimiter.APIRateLimitMiddleware(urlSanitizer))           // IP rate limit only

privateAPI := server.Group("/")
privateAPI.Use(authMiddleware.TokenAuthMiddleware(nil),                    // must be logged in
               rateLimiter.APIRateLimitForUserMiddleware(urlSanitizer))    // per-user rate limit
storageAPI := privateAPI.Group("/")
storageAPI.Use(middleware.RejectAuthApp())                                 // ...and NOT the Auth (2FA) app

adminAPI := server.Group("/admin")
adminAPI.Use(authMiddleware.TokenAuthMiddleware(nil),
             authMiddleware.AdminAuthMiddleware(),                         // must be an admin
             rateLimiter.AdminRateLimitMiddleware(urlSanitizer))

paymentJwtAuthAPI := server.Group("/")
paymentJwtAuthAPI.Use(authMiddleware.TokenAuthMiddleware(jwt.PAYMENT.Ptr()))           // PAYMENT JWT only

familyAuthAPI := server.Group("/")
// The middleware order matters. First, the userID must be set in the context, so that we can apply limit for user.
familyAuthAPI.Use(authMiddleware.TokenOrJWTAuthMiddleware(jwt.FAMILIES), ...)

publicCollectionAPI := server.Group("/public-collection")
publicCollectionAPI.Use(collectionLinkMiddleware.Authenticate(urlSanitizer), ...)   // album-link token
// ... /file-link, /public-memory, /cast likewise
authenticatorAPI := privateAPI.Group("/authenticator")
authenticatorAPI.Use(middleware.RequireAuthApp())                          // ONLY the Auth app
```

### Table of groups

| Group | Who gets in | Example route |
|---|---|---|
| `publicAPI` | anyone (rate-limited by IP) | `POST /users/ott`, `GET /ping` |
| `privateAPI` | any logged-in token | `POST /users/logout` |
| `storageAPI` | logged-in, app ≠ Auth | `POST /collections/share` (`main.go:823`) |
| `authenticatorAPI` | logged-in, app = Auth | `/authenticator/*` |
| `adminAPI` | logged-in + admin user ID | `/admin/*` |
| `accountsJwtAuthAPI` | ACCOUNTS-scoped JWT | `POST /passkeys/registration/begin` (`main.go:807`) |
| `paymentJwtAuthAPI` | PAYMENT-scoped JWT | billing routes |
| `familyAuthAPI` | token *or* FAMILIES JWT | family plan routes |
| `publicCollectionAPI` etc. | link/cast token, **no user** | `/public-collection/files` |

**Why a group per policy?** Security by *placement*: when you add a route,
the line you write — `storageAPI.POST(...)` vs `publicAPI.POST(...)` — *is*
the policy decision. You can't forget to add an auth check inside the handler,
because the handler is never reached without it. The flip side: putting a
route in the wrong group is the bug to look for in code review.

### App isolation: `RejectAuthApp` / `RequireAuthApp` (`pkg/middleware/auth.go:111-140`)

```go
func RejectAuthApp() gin.HandlerFunc {
    return func(c *gin.Context) {
        app, ok := auth.GetAuthenticatedApp(c)   // set by TokenAuthMiddleware
        if !ok { c.AbortWithStatusJSON(401, ...); return }
        if app == ente.Auth { c.AbortWithStatusJSON(403, gin.H{"error": "invalid app for endpoint"}); return }
        c.Next()
    }
}
```

Same user account, but a token minted for **Ente Auth** (the 2FA app) can't
read your photos, and a Photos token can't read your 2FA codes. Blast radius
reduction: compromise one app's token, you don't get the other app's data.

### Admin check (`pkg/middleware/auth.go:142`)

```go
admins := viper.GetIntSlice("internal.admins")
for _, admin := range admins { if int64(admin) == userID { c.Next(); return } }
admin := viper.GetInt("internal.admin")                       // single-ID fallback (env var quirk)
if len(admins) == 0 && admin != 0 && int64(admin) == userID { c.Next(); return }
// if no admins are set, then check if the user is first user in the system
if len(admins) == 0 && admin == 0 {
    id, err := m.UserAuthRepo.GetMinUserID()
    if err == nil && id == userID { c.Next(); return }
}
c.AbortWithStatusJSON(http.StatusUnauthorized, gin.H{"error": "insufficient permissions"})
```

Admin is a **config allow-list of user IDs**, not a DB role. Notable default:
on a self-hosted server with no admins configured, **the first user ever
created is admin**. If you self-host, either sign up first or set
`internal.admins` explicitly.

(Small nit: it returns 401 for "you're logged in but not admin"; 403 would be
the more conventional status. Doesn't affect security.)

---

## Layer 2: resource-level checks

### The role model (`server/ente/access.go`)

A **collection** (album/folder) has one owner and zero or more **sharees**,
each with a role. Stored in `collection_shares(collection_id, to_user_id, role_type, is_deleted)`.

```go
const (
    VIEWER       CollectionParticipantRole = "VIEWER"
    OWNER        CollectionParticipantRole = "OWNER"
    COLLABORATOR CollectionParticipantRole = "COLLABORATOR"
    ADMIN        CollectionParticipantRole = "ADMIN"
    UNKNOWN      CollectionParticipantRole = "UNKNOWN"
)

func (c CollectionParticipantRole) roleRank() int {
    switch c {
    case VIEWER: return 1
    case COLLABORATOR: return 2
    case ADMIN: return 3
    case OWNER: return 4
    default: return 0
    }
}
func (c CollectionParticipantRole) Satisfies(min *CollectionParticipantRole) bool {
    if min == nil { return true }
    return c.roleRank() >= (*min).roleRank()
}
func (c *CollectionParticipantRole) CanAdd() bool       { return *c == OWNER || *c == COLLABORATOR || *c == ADMIN }
func (c *CollectionParticipantRole) CanRemoveAny() bool { return *c == OWNER }
```

So it's **ordered RBAC**: roles form a ladder, and "needs at least X" is a
numeric compare.

| Action | VIEWER | COLLABORATOR | ADMIN | OWNER |
|---|:-:|:-:|:-:|:-:|
| See collection & files | ✓ | ✓ | ✓ | ✓ |
| Add files (`CanAdd`) | | ✓ | ✓ | ✓ |
| Share / change sharees (`collectionForShareMutation`) | | | ✓ | ✓ |
| Remove anyone's files (`CanRemoveAny`) | | | | ✓ |

(I built that table from the helper functions and `share.go`; individual
endpoints may add extra rules on top, so treat it as the general shape.)

### The shared checker: `pkg/controller/access/`

Instead of every controller writing its own "is this yours?" SQL, there's one
**access controller** with a small interface (`access/access.go`):

```go
type Controller interface {
    GetCollection(ctx *gin.Context, req *GetCollectionParams) (*GetCollectionResponse, error)
    VerifyFileOwnership(ctx *gin.Context, req *VerifyFileOwnershipParams) error
    CanAccessFile(ctx *gin.Context, req *CanAccessFileParams) error
}
```

**Collection check** (`access/collection.go:23`):

```go
func (c controllerImpl) GetCollection(ctx *gin.Context, req *GetCollectionParams) (*GetCollectionResponse, error) {
    collection, err := c.CollectionRepo.Get(req.CollectionID)
    if req.VerifyOwner && req.ActorUserID != collection.Owner.ID {
        return nil, ente.ErrPermissionDenied                  // → 403
    }
    if req.ActorUserID != collection.Owner.ID {
        shareeRole, err := c.CollectionRepo.GetCollectionShareeRole(req.CollectionID, req.ActorUserID)
        if err != nil { return nil, err }                     // no share row → sql.ErrNoRows → 404 (!)
        role = *shareeRole
    } else {
        role = ente.OWNER
    }
    if app, ok := auth.GetAuthenticatedApp(ctx); ok && collection.App != string(app) {
        return nil, ente.ErrPermissionDenied                  // Locker token can't read a Photos album
    }
    if !req.IncludeDeleted && collection.IsDeleted { return nil, ente.ErrNotFound }
    return &GetCollectionResponse{Collection: collection, Role: &role}, nil
}
```

Note the **404 for strangers**: if you're neither owner nor sharee, the share
lookup returns no row, and `handler.Error` maps `sql.ErrNoRows` → 404
(`pkg/utils/handler/handler.go:132`). So a stranger probing IDs can't tell
"exists but not yours" from "doesn't exist". (Whether that's deliberate or a
side effect, I can't tell from the code — but it's the behaviour.)

**File check** (`access/file.go:33`) — the trickier one, because a file can be
visible to you via *any* collection shared with you:

```go
func (c controllerImpl) CanAccessFile(ctx *gin.Context, req *CanAccessFileParams) error {
    ownerToFilesMap, err := c.FileRepo.GetOwnerToFileIDsMap(ctx, req.FileIDs)
    // every requested file must exist
    if fileCount != len(req.FileIDs) { return ente.ErrPermissionDenied }

    for owner, fileIDs := range ownerToFilesMap {
        if owner == req.ActorUserID { continue }              // my own files: fine
        if sharedCollections == nil {                          // lazy: fetched at most once
            sharedCollections, err = c.CollectionRepo.GetCollectionsSharedWithOrByUser(req.ActorUserID)
        }
        // someone else's files: each must sit in a collection I can see
        if existsErr := c.CollectionRepo.DoAllFilesExistInGivenCollections(fileIDs, sharedCollections); existsErr != nil {
            return ente.ErrPermissionDenied
        }
    }
    return nil
}
```

Worked trace: user **1580** asks for files `[10, 11, 20]`.

```
GetOwnerToFileIDsMap([10,11,20])
  → { 1580: [10, 11],  2222: [20] }       fileCount = 3 == len(req) ✓

owner 1580 == actor 1580  → skip (own files)
owner 2222 != actor
   sharedCollections = GetCollectionsSharedWithOrByUser(1580) → [77, 91]
   DoAllFilesExistInGivenCollections([20], [77, 91])
       file 20 is in collection 91 (2222 shared it with 1580) ✓
→ return nil  (allowed)

If file 20 were only in collection 55 (not shared with 1580):
   DoAllFilesExistInGivenCollections → error → ErrPermissionDenied → 403
```

Note it's **all-or-nothing**: one forbidden file in a batch fails the whole
request. Safer than partial results — no "which of these did I get?" leak.

### Example: sharing requires ADMIN or OWNER (`pkg/controller/collections/share.go:283`)

```go
func (c *CollectionController) collectionForShareMutation(ctx *gin.Context, collectionID, actorUserID int64) (ente.Collection, error) {
    collection, err := c.getCollectionForApp(ctx, collectionID)
    if actorUserID == collection.Owner.ID { return collection, nil }
    shareeRole, err := c.CollectionRepo.GetCollectionShareeRole(collectionID, actorUserID)
    if errors.Is(err, sql.ErrNoRows) { return ente.Collection{}, ente.ErrPermissionDenied }
    if shareeRole == nil || *shareeRole != ente.ADMIN { return ente.Collection{}, ente.ErrPermissionDenied }
    return collection, nil
}
```

---

## Where E2EE fits into authorization

Server-side authorization controls access to **ciphertext**. The actual
ability to *read* a shared album comes from crypto: when the owner shares
collection 77 with you, their client encrypts `collectionKey` to **your public
key** and sends that blob (`req.EncryptedKey` in `Share`). The server stores it
in `collection_shares` but can't open it.

So there are two independent gates:

```
Server authz says yes  + you have the decrypted collectionKey  → you see photos
Server authz says yes  + no key                                → you get noise
Server authz says no                                           → you get nothing
```

Even a bug in Layer 2 would leak *encrypted* bytes, not photos. That's
defence in depth — and the reason Ente can be open source about its server
without much worry.

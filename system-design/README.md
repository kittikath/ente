# Ente — System Design Notes

A study guide to how the Ente monorepo is built: where things live, how the
pieces are deployed, how a user proves who they are (authentication), and how
the server decides what they may touch (authorization).

All code snippets are copied from this repo and cite `path:line` so you can
open the real thing. Line numbers were correct when written; if they drift,
search for the function name.

## Reading order

| # | File | Question it answers |
|---|------|---------------------|
| 1 | [01-folder-structure.md](01-folder-structure.md) | Where is everything, and why is it laid out like that? |
| 2 | [02-infrastructure.md](02-infrastructure.md) | What runs where? Server, DB, object storage, workers. |
| 3 | [03-authentication.md](03-authentication.md) | How does login work, what is a token, how is it checked? |
| 4 | [04-authorization.md](04-authorization.md) | Once logged in, what are you allowed to do? |
| 5 | [05-request-trace.md](05-request-trace.md) | One real request, traced step by step through every layer. |
| 6 | [06-code-quality-review.md](06-code-quality-review.md) | Is the code any good? Pros, cons, and what to fix first. |

## The one-paragraph summary

Ente is **end-to-end encrypted**: the server (called **museum**, Go) stores
ciphertext and metadata it cannot read. Clients (Flutter mobile, Next.js web,
Electron desktop, a Go CLI) do all encryption. Museum keeps users, tokens,
collections and file *pointers* in **Postgres**, and the encrypted file bytes
in **S3-compatible buckets** (replicated to 3 providers). Clients upload and
download bytes **directly to/from S3 via presigned URLs** — museum only hands
out the URLs. Authentication is an opaque random token, stored server-side as a
SHA-256 hash, sent in `X-Auth-Token`. Authorization is done in two layers:
**route-group middleware** (are you logged in? admin? right app?) and
**controller-level ownership/role checks** (do you own / share this
collection or file?).

## The core analogy

Think of Ente as a **safe-deposit vault**:

- The **bank (museum)** runs the building, checks your ID at the door, and
  knows which box number is yours.
- The **boxes (S3 buckets)** hold your stuff, but everything inside is locked
  with *your own* padlock (client-side encryption). The bank never has that key.
- Your **ID card (auth token)** gets you through the door. The bank keeps a
  photocopy-fingerprint (hash) of it, not the card itself.
- **Authorization** is the clerk checking "is box #42 registered to you, or did
  its owner give you access?" before letting you near it.

So even if the bank is robbed, the robber gets locked boxes. That's why the
auth system is about *access to ciphertext*, while confidentiality comes from
the crypto described in [`/architecture/README.md`](../architecture/README.md).

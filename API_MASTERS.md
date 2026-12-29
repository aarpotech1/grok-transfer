# API Mastery — Ricky's Curriculum

A self-paced course on APIs, written for the AI working on this build. Each
module lists what to learn, the official reading, a lab using this app's own
code, and a question to answer before moving on.

## Module 1 — HTTP fundamentals

- Methods and their contracts: GET (safe, idempotent), PUT (idempotent
  replace), POST (create), PATCH (partial), DELETE.
- Status codes that matter: 200, 201, 204, 301/304, 400, 401 vs 403 vs 404,
  409, 422, 429, 500/502/503.
- Headers: `Accept`, `Content-Type`, `Authorization`, `If-None-Match`,
  `ETag`, `Retry-After`, `X-RateLimit-*`.
- **Reading:** RFC 9110 (HTTP Semantics) —
  <https://www.rfc-editor.org/rfc/rfc9110>
- **Lab:** read `ghApi()` in `index.html`. Note how it sets `method`,
  `headers` and `body`, and how it turns a non-OK response into an `Error`
  carrying the server's `message`.
- **Check:** why does the app use PUT (not POST) to write a file to GitHub?

## Module 2 — REST design

- Resources, nouns in URLs, collections and items, `owner/repo/contents/path`.
- Pagination: `per_page`, `page`, `Link` headers; why the app caps lists.
- Versioning: media types (`Accept: application/vnd.github+json`) and
  explicit headers (`X-GitHub-Api-Version: 2022-11-28`).
- **Reading:** GitHub REST API —
  <https://docs.github.com/en/rest> · Versioning —
  <https://docs.github.com/en/rest/about-the-rest-api/api-versions>
- **Lab:** map every `ghApi(...)` call in the app to a resource, a method and
  the status codes it expects.
- **Check:** what would you change to make the sync endpoint paginate beyond
  100 repositories?

## Module 3 — Authentication and authorization

- Tokens: classic PATs with scopes vs fine-grained PATs with permissions.
- `Authorization: Bearer <token>`; never put tokens in URLs or logs.
- Checking identity (`GET /user`), reading granted scopes from
  `x-oauth-scopes`, verifying a token before trusting it.
- Token storage: this app keeps it in the device's `localStorage` only.
- OAuth as the next step: authorization code + PKCE for user-facing sign-in,
  and why a public client must never hold a secret.
- **Reading:** GitHub auth —
  <https://docs.github.com/en/rest/authentication/authenticating-to-the-rest-api> ·
  OAuth 2.0 (RFC 6749) — <https://www.rfc-editor.org/rfc/rfc6749> · PKCE
  (RFC 7636) — <https://www.rfc-editor.org/rfc/rfc7636>
- **Lab:** read `ghVerify()` and `formatScopes()`. Explain how a bad token is
  reported ("Token not verified (Bad credentials)").
- **Check:** what is the least privilege a token needs for this app?

## Module 4 — Errors, rate limits and resilience

- Reading error bodies before throwing; surfacing the server's message.
- Rate limits (`403`/`429`), `Retry-After`, exponential backoff, jitter.
- Timeouts and cancellation with `AbortController`.
- Idempotency: safe retries (PUT is idempotent, POST is not).
- **Reading:** GitHub rate limits —
  <https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api> ·
  MDN AbortController —
  <https://developer.mozilla.org/en-US/docs/Web/API/AbortController>
- **Lab:** point out where the app retries a failed "check for an existing
  file" as a plain create.
- **Check:** sketch a backoff wrapper for `ghApi()`.

## Module 5 — Caching and conditional requests

- Memory cache keys, invalidation on write, why `cache: "no-store"` for
  manifests but a private map for API GETs.
- Conditional requests: `ETag` + `If-None-Match` → `304 Not Modified`.
- **Reading:** RFC 9111 (HTTP Caching) —
  <https://www.rfc-editor.org/rfc/rfc9111>
- **Lab:** `memCache` is cleared on sign-out and before every push. Explain
  both decisions.
- **Check:** when is a stale cache worse than no cache?

## Module 6 — Browser APIs that talk to services

- `fetch`, `XMLHttpRequest` (legacy), `navigator.sendBeacon` (fire-and-forget),
  `WebSocket` / `EventSource` for streams.
- CORS: simple requests, preflight, why the server decides.
- **Reading:** MDN Fetch API —
  <https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API> · MDN CORS —
  <https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS> ·
  MDN Server-sent events —
  <https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events>
- **Lab:** describe what headers a browser sends to
  `api.github.com` on this app's PUT and why no preflight is needed.
- **Check:** when would WebSockets beat polling here?

## Module 7 — GitHub's API in depth

- Contents API (read/write files, base64 payloads, `sha` for updates).
- Git Data API: trees and blobs (bulk reads, atomic multi-file commits).
- Commits, branches, refs, pull requests, issues, releases.
- GraphQL API for fewer round trips and precise fields.
- Webhooks for push events.
- **Reading:** Contents — <https://docs.github.com/en/rest/repos/contents> ·
  Git data — <https://docs.github.com/en/rest/git> · Commits —
  <https://docs.github.com/en/rest/commits/commits> · GraphQL —
  <https://docs.github.com/en/graphql> · Webhooks —
  <https://docs.github.com/en/webhooks>
- **Lab:** `ghPushFiles()` commits one file at a time. Design a bulk version
  using the Git Data API (one tree, one commit, one ref update).
- **Check:** what are the trade-offs of bulk commits vs per-file commits for
  the transfer log?

## Module 8 — Payload formats and encoding

- JSON, base64 (`btoa`/`atob` with UTF-8 care), UTF-8 vs UTF-16 strings.
- Content types and `charset`.
- Hashing as an API contract: SHA-256 manifests, CRC-32 in zip.
- **Reading:** RFC 8259 (JSON) — <https://www.rfc-editor.org/rfc/rfc8259> ·
  MDN btoa — <https://developer.mozilla.org/en-US/docs/Web/API/Window/btoa> ·
  MDN TextEncoder — <https://developer.mozilla.org/en-US/docs/Web/API/TextEncoder>
- **Lab:** `b64encode()`/`b64decode()` round-trip unicode — find the test that
  proves it ("base64 round-trips text including unicode").
- **Check:** why can't plain `btoa("héllo")` be trusted?

## Module 9 — Designing an API (this app's own)

- The bundle format is the app's API: header rules, fence escaping, manifest,
  lenient parsing for real-world senders.
- Backwards compatibility: accepting old and new shapes, never silently
  dropping files.
- Versioning of local files (`updates.json`, `drivers.json`), and the
  in-memory vault interface (`vaultPut`/`vaultAll`/`vaultDelete`).
- **Reading:** API evolution notes in `BUILD_STUDY.md` · SemVer —
  <https://semver.org/>
- **Lab:** add a new accepted header style to `parseBundle()` and a matching
  diagnostics test.
- **Check:** what makes a parser "strict in what it sends, lenient in what it
  accepts"?

## Module 10 — API security

- Least privilege, token scopes, short-lived tokens, revocation.
- Secrets on the client: what `localStorage` protects against and what it
  doesn't.
- Input validation: `validRepo()`, `safePath()` (path traversal), base64
  decode limits.
- Supply chain: zero dependencies means zero third-party API risk.
- **Reading:** OWASP API Security Top 10 —
  <https://owasp.org/API-Security/editions/2023/en/0x11-t10/> · MDN Storage
  security —
  <https://developer.mozilla.org/en-US/docs/Web/Security/Types_of_attacks>
- **Lab:** list every place user input reaches an API call or a filename, and
  the guard on each.
- **Check:** what would you add if this app ever needed a server?

## Quick reference

```text
GET     safe, repeatable, cacheable
PUT     idempotent replace / create-at-known-path
POST    create / non-idempotent
PATCH   partial update
DELETE  idempotent remove

200 OK · 201 Created · 204 No Content · 304 Not Modified
400 Bad Request · 401 Unauthorized · 403 Forbidden · 404 Not Found
409 Conflict · 422 Unprocessable · 429 Too Many Requests · 5xx Server Error

Rate limited?  403/429 + Retry-After  → back off with jitter
Token invalid? 401 → re-authenticate, don't loop
Cache hit?     ETag + If-None-Match → 304
Write a file?  GET sha, PUT base64 + sha + message + branch
```

## Capstone

Write a short design for "Grok Transfer sync v2": bulk commits with the Git
Data API, conditional GETs with ETags, OAuth device flow so no manual token is
pasted, and a signed transfer log. For each decision, cite the doc that backs
it. That is the exam.

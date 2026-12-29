# Grok Transfer — Build Study & Sources

A study guide for this build: what it is made of, how each part works, and the
official documentation ("courses") behind every piece of it. Everything here
is plain web platform code in one file — no libraries, no build step.

## 1. What the build is

`index.html` is a complete single-file app. It has four tabs:

| Tab | Purpose |
|---|---|
| **To Grok** | Pick text files, build one Markdown bundle, share/copy/save it |
| **From Grok** | Paste or load a bundle, split it into files, verify fingerprints, save as zip |
| **GitHub** | Sign in with a token, browse repos/branches/commits, pull and push files, sync, auto-sync |
| **Vault** | Back up files and bundles into local IndexedDB (5 GB tier, 9 GB upgrade) |

Supporting files: `README.md` (usage), `AGREEMENT.md` (cooperation terms),
`updates.json` (app release manifest), `drivers.json` (per-entity driver
versions), `index.html` (the app).

## 2. Code map (by function, inside `index.html`)

| Area | Functions |
|---|---|
| Version & updates | `APP_VERSION`, `versionParts`, `compareVersions`, update button handler |
| Tabs | `TABS`, `TAB_KEYS`, `show`, `tabKeys` |
| Sizing | `humanSize` |
| To Grok list | `renderTo`, `uniquePath`, `looksBinary`, `addTextFile`, `addFiles` |
| Bundle | `fenceFor`, `manifestFor`, `readManifest`, `bundleFor`, `buildBundle` |
| Fingerprints | `sha256`, `fileHash`, `shortHash`, `utf8` |
| Splitting | `safePath`, `explicitPath`, `loosePath`, `fenceOn`, `parseBundle` |
| Saving | `saveBlob`, `download`, `copyText` |
| Zip | `crc32`, `zipDate`, `zipFiles` |
| GitHub | `ghApi`, `loadSettings`, `saveSettings`, `ghPersist`, `ghVerify`, `ghLoadRepos`, `ghLoadBranches`, `ghLoadCommits`, `ghRefreshView`, `ghPushFiles`, `ghAllFiles`, `ghReadForm` |
| Transfers | `logTransfer`, `ghLogText`, `ghFlushLog`, `ghAutoSync`, `backupAuto` |
| Parties & sign-in | `refreshParty`, `sso`, `loadSso`, `isAuthed`, `propagateAuth` |
| Drivers & health | `DRIVERS`, `renderDrivers`, `checkDrivers`, `checkAppUpdate`, `selfCheck`, `startUpkeep` |
| Vault | `vaultOpen`, `vaultTx`, `vaultPut`, `vaultAll`, `vaultDelete`, `vaultClear`, `vaultSave`, `vaultRestore`, `renderVault`, `refreshStorage`, `capacityNote`, `setVaultTier` |
| Tests | `diagTests`, `runDiagnostics`, `memCache` |

## 3. Bundle format

```text
# Grok Transfer bundle

Files: N
Send the files back in this same format.

<!-- GROK-TRANSFER-MANIFEST sha256
path<TAB>bytes<TAB>sha256hex
-->

=== FILE: path ===
```<fence>
file content
```
```

- Fence length is computed from the longest backtick run in the file, so
  content containing backticks never breaks the block.
- The manifest is an HTML comment, invisible in rendered Markdown, so any
  reader passes it through untouched.
- The splitter is deliberately lenient: `=== FILE: path ===`,
  `### File: path`, or a heading / bold / `code` path line directly above a
  fenced block; any language tag; closing fence at least as long as opening.

**Docs:** CommonMark fenced code blocks —
<https://spec.commonmark.org/0.31.2/#fenced-code-blocks> · GitHub Flavored
Markdown spec — <https://github.github.com/gfm/>

## 4. Fingerprints (SHA-256)

Implemented from scratch in ~45 lines (`sha256`) so it works in any webview,
including ones without `crypto.subtle` or a secure context. Works on UTF-8
bytes from `utf8()` (`TextEncoder` with a fallback).

**Docs:** FIPS 180-4 (SHA-256) —
<https://csrc.nist.gov/pubs/fips/180-4/upd1/final> · MDN TextEncoder —
<https://developer.mozilla.org/en-US/docs/Web/API/TextEncoder>

## 5. Zip writer

A store-only (no compression) ZIP writer: local file headers, central
directory, end-of-central-directory record, CRC-32 per file, UTF-8 name flag
(`0x0800`), and duplicate-name numbering.

**Docs:** PKWARE APPNOTE (ZIP specification) —
<https://pkware.cachefly.net/webdocs/casestudies/APPNOTE.TXT> · MDN Blob —
<https://developer.mozilla.org/en-US/docs/Web/API/Blob>

## 6. Saving files on iPhone

`saveBlob()` uses the Web Share API with a `File` when `navigator.canShare`
supports files (Save to Files / AirDrop / open in another app — the reliable
path inside the FreeMilk webview), and falls back to an `<a download>` blob
download. Clipboard copying falls back to `execCommand("copy")`.

**Docs:** MDN Web Share API —
<https://developer.mozilla.org/en-US/docs/Web/API/Web_Share_API> ·
MDN Navigator.canShare —
<https://developer.mozilla.org/en-US/docs/Web/API/Navigator/canShare> ·
MDN Clipboard API —
<https://developer.mozilla.org/en-US/docs/Web/API/Clipboard_API>

## 7. GitHub integration

All calls go to `https://api.github.com` with:

```text
Accept: application/vnd.github+json
X-GitHub-Api-Version: 2022-11-28
Authorization: Bearer <token>
```

Endpoints used:

| Method | Endpoint | Used for |
|---|---|---|
| GET | `/user` | Verify token, get `@login` |
| GET | `/user/repos` | Repository picker |
| GET | `/repos/{owner}/{repo}/branches` | Branch picker |
| GET | `/repos/{owner}/{repo}/commits` | Recent commits list |
| GET | `/repos/{owner}/{repo}/git/trees/{branch}?recursive=1` | List repo files |
| GET | `/repos/{owner}/{repo}/git/blobs/{sha}` | Read a file's content |
| GET | `/repos/{owner}/{repo}/contents/{path}` | Check for an existing file (SHA) or read the saved bundle |
| PUT | `/repos/{owner}/{repo}/contents/{path}` | Create or update a file (base64 content) |

Also read from responses: the `x-oauth-scopes` header (shown as the token's
permissions). GET responses and fingerprints are cached in memory (`memCache`)
and cleared on sign-out and before any push.

**Docs:** GitHub REST API —
<https://docs.github.com/en/rest> · Authentication —
<https://docs.github.com/en/rest/authentication/authenticating-to-the-rest-api> ·
Repositories contents —
<https://docs.github.com/en/rest/repos/contents> · Git trees/blobs —
<https://docs.github.com/en/rest/git> · Commits —
<https://docs.github.com/en/rest/commits/commits> · Rate limits —
<https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api>

## 8. Local storage (Vault)

IndexedDB database `grok-transfer-vault`, object store `items`, key
`id = kind + ":" + path`, items `{id, kind, path, text, size, savedAt}`.
Kinds: `to`, `from`, `bundle`. Backups target 5 GB (9 GB tier).

- `navigator.storage.estimate()` reports used/quota; `navigator.storage.persist()`
  asks the browser not to evict the data.
- Small settings (GitHub token/repo/branch, sign-in switches, parties, auto
  backup, vault tier) live in `localStorage` as JSON.

**Docs:** MDN IndexedDB —
<https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API> ·
MDN StorageManager —
<https://developer.mozilla.org/en-US/docs/Web/API/StorageManager> ·
MDN localStorage —
<https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage>

## 9. Drivers, updates and upkeep

- `updates.json` — app release: `version`, `released`, `notes`.
- `drivers.json` — per-entity driver versions for `grok`, `fluidmilk`, `muse`.
- On load: saved GitHub token auto-verifies; drivers are fetched; shared
  sign-in propagates to enabled entities.
- Timers: self-check (all diagnostics) every 60 s; driver check every 300 s;
  again when the tab becomes visible.

## 10. Accessibility and motion

ARIA tablist/tab/tabpanel wiring with arrow-key navigation, `role="status"`
live regions, 44 px touch targets, `:focus-visible` outlines, and
`prefers-reduced-motion` disabling the FluidMilk animations.

**Docs:** WAI-ARIA Authoring Practices — Tabs pattern —
<https://www.w3.org/WAI/ARIA/apg/patterns/tabs/> · MDN prefers-reduced-motion —
<https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion>

## 11. Tests

`diagTests()` holds 40 checks (round trips, parser variants, SHA-256 vectors,
zip structure and CRC, manifest tamper detection, base64 unicode, cache and
memory tests, credentials save/restore, transfer log, parties, drivers,
shared sign-in, vault tiers, UI wiring). **Run diagnostics** shows PASS/FAIL;
the same suite runs quietly every minute as the self-check.

## 12. Study path (in order)

1. Markdown fence syntax and the bundle format (section 3).
2. SHA-256: how hashing turns a file into a 64-hex fingerprint (section 4).
3. ZIP file structure: headers, central directory, CRC-32 (section 5).
4. Web platform file I/O: FileReader, Blob, Web Share, downloads (section 6).
5. GitHub REST API: auth, contents, trees, commits (section 7).
6. IndexedDB and quota APIs (section 8).
7. Accessibility patterns for tabs and live status (section 10).
8. Testing in the browser: deterministic pure functions first (section 11).

# Grok Transfer — by AARPOTECH 1

Property of AARPOTECH 1. Copyright (c) 2026 AARPOTECH 1. All rights reserved.
Brought to you by AARPOTECH 1. Design credit: AARPOTECH 1 and FluidMilk.
Thank you to FluidMilk, Grok and Muse AI for working together.

A single-page tool that moves files between Grok and FreeMilk as one Markdown
bundle. It runs entirely on the device; nothing is uploaded anywhere.
AARPOTECH 1 works with **The Big Three** — FluidMilk, Grok and Muse AI — on it; see [AGREEMENT.md](AGREEMENT.md). It carries the FluidMilk
look: soft milky waves drifting behind the page and a milk-pour reveal when
switching tabs (pure CSS, off when reduced motion is on).

It is built to work inside the FreeMilk webview: saving a file uses the iOS
share sheet (Save to Files, open in Grok, AirDrop) when the device supports
sharing files, and falls back to an ordinary download otherwise; Copy falls
back to a selection copy when the async clipboard API is blocked.

## Memory

Below the Vault list is a Memory panel: cached item count and size, the
cache limit, the app's RAM budget, and the browser's heap use when it reports
it.

- **Defragment memory** clears the in-memory cache, forgets remembered
  fingerprints (they recompute lazily), sets the memory budget to a clean
  128 MB, and reports its numbers before and after — cached items and bytes
  before/after, bytes freed, budget change and fingerprints reset. The last
  run's numbers stay on the Memory line.
- **Add RAM (+64 MB)** raises the app's memory budget up to 1024 MB (saved on
  the device); the cache limit follows it (~32 entries per MB), and the oldest
  cached entry is evicted first when the limit is reached.

## Study guide

[BUILD_STUDY.md](BUILD_STUDY.md) maps the build function by function and links
the official documentation behind every part of it — bundle format, SHA-256,
ZIP, GitHub REST API, IndexedDB, Web Share and accessibility patterns.
[API_MASTERS.md](API_MASTERS.md) is a ten-module API curriculum with labs
against this code, [STORAGE_MANAGER.md](STORAGE_MANAGER.md) is the design
of the Vault's storage manager, and [DATA_STORAGE_STUDY.md](DATA_STORAGE_STUDY.md)
studies data, storage and zip backup practice.

## Vault — local storage

The **Vault** tab keeps backups on the device in IndexedDB (not the tiny
~5 MB local-storage bucket), raised from 100 MB to **5 GB** — with a **9 GB**
tier as a **$1 upgrade**, chosen from the Vault space selector (the choice is
remembered on the device).

- The header line reports how much local storage is used and available, and
  says whether there is "enough room for 5 GB backups". The app asks the
  browser for persistent storage on the first backup.
- **Back up To Grok files**, **Back up bundle** and **Back up split files**
  save what is currently in those places; **Auto-backup** does the same
  automatically whenever a bundle is built or a reply is split.
- Each saved item lists its path, which side it came from, its size, and has
  **restore** and **delete**. Restoring puts it straight back in To Grok or
  From Grok.
- **Export backup** writes `grok-transfer-backup.json` (share sheet or
  download); **Import backup** loads one back in; **Clear vault** empties it.

## Shared sign-in

Sign in once and the authentication carries to all three entities — Grok,
FluidMilk and Muse AI — so being authenticated in one means being
authenticated in the others. Each driver row shows who it is signed in as.

It is on by default. **Auto-authenticate all three** is the master switch and
below it each entity has its own switch: turn any one off and it stops
carrying the sign-in there ("auto sign-in off"), while the others stay signed
in. The switches are remembered on the device. Signing out clears it for all
three; a token that has not been verified yet reads "not verified yet".

## Drivers, memory tests and automatic upkeep

The footer shows a status row for each entity's driver — **Grok**,
**FluidMilk** and **Muse AI** — with its version and state: up to date,
update available, contacting, or no contact. Versions are published in
`drivers.json`; to ship a driver update for an entity, raise its `version`
there and the next check offers it.

- **Check drivers now** contacts the manifest straight away.
- On its own, the app re-checks every five minutes (and on returning to the
  screen), and runs the whole diagnostics suite as a quiet **self-check every
  minute**, reporting the score and how many items are in the memory cache.
- Diagnostics include **memory tests**: the in-memory cache is filled with 250
  entries and cleared, and a ~240 KB file is fingerprinted (checked for length,
  determinism and reasonable time).
- If `updates.json` names a newer app version, the version line says so.

## Parties and the transfer log

Files move between any of the three — **Grok**, **FluidMilk** and **Muse AI**.
The To Grok tab has a *Send to* choice and the From Grok tab a *Received from*
choice (the headings follow your pick, and the choice is remembered on the
device), so a move can go Grok → FluidMilk, FluidMilk → Muse AI, or any other
way round.
**Replit** is also available in both choices. It is a transfer label only: files
still move by copy, share or download, with no Replit account connection.

Every transfer is noted. Each send appends a line to an on-device log —

```text
- 2026-01-06T12:00:00Z — FluidMilk → Muse AI — 2 file(s): notes/plan.md, grok-transfer-bundle.md (bundle pushed)
```

— and whenever the repository is reachable (auto-sync or any push/pull) the
log is written to `grok-transfer-log.md` in the repo, so the transfer history
is safe on GitHub and nothing is lost.

## GitHub

The **GitHub** tab wears GitHub's own colours (light and dark) and covers
repository work:

- **Sign in** with a GitHub token; pick from your repositories with the
  **Or pick one of your repositories** menu (or type `owner/repo`), and pick a
  **branch** the same way.
- **Recent commits** shows the last ten commits on the chosen branch, with
  short SHA, message and date — refreshed after every push and by **Refresh
  repository view**.
- **Pull files → To Grok**, **Pull bundle → From Grok**, **Push To Grok → repo**,
  **Push split files → repo**, **Sync everything → repo**, and **Auto-sync**.

Sign in with a GitHub token (classic or fine-grained, with repo read/write for
the repositories you use). The token is kept on the
device in local storage and is only sent to `api.github.com`; **Sign out**
removes it.

A saved token activates automatically when the app opens: it is checked
against `api.github.com/user`, the account (@login) is shown, and the status
line reports "authenticity verified ✓" plus the permissions GitHub lists for
the token (classic scopes, or "fine-grained token" when none are listed).

- **Pull files → To Grok** reads the repository tree on the chosen branch and
  adds its text files (up to 30, 200 KB each) to the To Grok list, so they can
  be bundled for Grok or FreeMilk in one step.
- **Pull bundle → From Grok** fetches `grok-transfer-bundle.md` from the repo,
  splits it, checks every file against its fingerprints, and opens From Grok.
- **Push To Grok → repo** commits the picked files plus the built bundle
  (`grok-transfer-bundle.md`) to the branch.
- **Push split files → repo** commits the files currently split in From Grok.
- **Sync everything → repo** commits all of the above together (later copies
  win on clashing paths), so nothing is left behind.
- **Auto-sync** keeps the repository current on its own: building a bundle or
  splitting a reply commits those files and the bundle to GitHub, with a
  commit message per file, so every transfer is documented there.

Fetched API responses and file fingerprints are kept in an in-memory cache
for the session (cleared on sign-out and before a push), and GET responses
also go into a **bounded on-device data cache** (IndexedDB, 3 MB cap,
oldest-first eviction, fresh for 5 minutes for commits and 1 hour for repo
lists, trees and files). The Vault shows its size, has a **Clean data cache**
button, and a **Clear data cache** button; the token is never stored in it.

The cache cleaner decides what is "right" to keep, in this order: empty
entries, expired ones (each entry carries its own lifetime — 5 minutes for
commits, 1 hour otherwise), oversized ones (over 512 KB), and then the
**least-recently-used** entries until the cache is back under a 1.5 MB
high-water mark (3 MB hard cap). Every cache hit marks the entry as just
used, so frequently read data survives. It runs after every cache write, on
the minute self-check, and on demand, and the Vault reports how many sweeps
have run and how much has been removed.

## One file, updatable

The whole app is one self-contained `index.html` — styles, script, credits,
agreement summary and diagnostics are all combined inside it, so it can be
copied anywhere and still works.

- The app shows its version in the footer (currently `2.0.0`).
- Releases are declared in `updates.json` (`version` plus `notes`). Raise it
  when you change the app, and bump `APP_VERSION` in `index.html` to match.
- **Check for updates** in the footer reads `updates.json` and, if it names a
  newer version, offers **Reload to update** (reloads with a cache-busting
  `?v=` so the new build is fetched).

## Use

- **To Grok**: pick files, tap *Build bundle*, then *Copy*, *Share* or *Save .md* into the Grok app. Duplicate file names are numbered instead of clashing, and files that look binary are flagged (only text transfers cleanly).
- **From Grok**: paste (or *Paste* from the clipboard, or load a saved bundle file), tap *Split into files*, check the ✓ / ✗ fingerprints, then save each file on its own or *Save all (.zip)* to get every file in one zip with its folders kept (built on the device, no dependencies).

## Diagnostics

*Run diagnostics* in the footer runs a built-in self-test on the device
(fence escaping, bundle build/split round trip, the accepted Grok header
styles, zip contents and CRC, path safety, UI wiring) and reports PASS/FAIL
per check. Nothing is sent anywhere.

## Identification and integrity

Every file is fingerprinted with SHA-256 on the device. The built bundle
carries a manifest in an invisible Markdown comment:

```text
<!-- GROK-TRANSFER-MANIFEST sha256
notes/plan.md	1234	<sha256 hex>
-->
```

Because it is a plain comment, Grok, FreeMilk and Muse AI pass it through
untouched. When a bundle is split back, each file's fingerprint is checked
against the manifest: ✓ verified, ✗ changed since the bundle was built, or
unmarked when the bundle had no manifest. Nothing is uploaded — the SHA-256
is computed in the page itself, so it works on every platform.

## Bundle format

```text
=== FILE: notes/plan.md ===
```markdown
...file content...
```
```

Each `=== FILE: path ===` line starts a file; the fenced block under it is its
content. Grok sends files back in the same format.

The splitter is lenient so real Grok replies still work: `### File: path`
headings, or a heading / bold / `code` path line right above a fenced block,
with any fence length, language tag or closing fence as long as it is at
least as long as the opening one. A saved bundle file (.md / .txt) can be
loaded directly too.

# Storage Manager — Design

How Grok Transfer decides what to keep, where, and what to evict. It is
implemented in `index.html` (Vault tab) and documented here.

## Goals

1. Keep backups on the device, big enough to matter (5 GB tier, 9 GB upgrade).
2. Never lose data to a silent quota error: measure, show, enforce.
3. Stay dependency-free and work offline.

## Where data lives

| Store | Contents | Size | Notes |
|---|---|---|---|
| `localStorage` (`grok-transfer-github`, `-sso`, `-parties`, `-vault-auto`, `-vault-tier`) | settings and the GitHub token | a few hundred bytes | synchronous, JSON |
| IndexedDB `grok-transfer-vault` → store `items` | backed-up files and bundles | up to the tier | asynchronous, handles GBs |

Item shape:

```text
{ id: "<kind>:<path>", kind: "to" | "from" | "bundle", path, text, size, savedAt }
```

`id` is stable per kind and path, so re-backing-up replaces rather than
duplicates. `size` is UTF-8 byte length, used for accounting.

## Quota model

- `VAULT_TIERS = { five: 5 GiB, nine: 9 GiB }`; the tier choice is persisted
  (`grok-transfer-vault-tier`) and drives `VAULT_TARGET`.
- `navigator.storage.estimate()` reports the browser's real quota and usage;
  the Vault tab shows it and says whether the tier fits.
- `navigator.storage.persist()` is requested on the first backup so the
  browser is less likely to evict the data.

## The manager API

```text
storagePlan(items, limit) -> { drop: [ids, oldest first], total }
vaultUsage(items)         -> { count, bytes, byKind }
renderUsage(items)        -> updates the usage bar and the breakdown line
vaultEnforce(limit)       -> deletes the oldest items until total <= limit
vaultPrune()              -> vaultEnforce(60% of tier)  ("Free up space")
vaultSave(kind, files)    -> put, then enforce the tier, then re-render
vaultRestore(item)        -> put an item back in To Grok or From Grok
vaultDelete / vaultClear  -> remove one / all
```

Eviction is **oldest-first (LRU by `savedAt`)**, computed by `storagePlan()` as
a pure function so it is easy to test: the diagnostics suite checks that it
keeps everything when it fits, drops exactly the oldest item when one is
needed, and drops several when far over the limit.

## UI

- Usage bar: width is `used / tier` (capped at 100%), turns red near 80%.
- Usage line: bytes used of the tier, percent, item count, and per-kind
  breakdown (To Grok / From Grok / bundles).
- **Free up space**: trims to 60% of the tier by dropping the oldest items,
  reporting how many were removed and how much was freed.
- Per-item **restore** and **delete**, plus **Export backup** (JSON) and
  **Import backup** for moving the vault between devices.

## Failure handling

- IndexedDB unavailable → vault operations reject, and the tab says
  "Vault unavailable: …" instead of breaking the app.
- Quota exceeded during `put` → error caught, message shown, existing items
  untouched (transaction aborts).
- localStorage blocked (private mode) → `loadSettings`/`saveSettings` swallow
  the error and return empty/false; settings simply do not persist.
- Saving past the tier evicts oldest items rather than failing the save; if a
  single item is larger than the tier, the plan drops everything older and
  keeps the new one.

## Data cache and its cleaner

GitHub GET responses are cached twice: in memory (`memCache`, session only)
and persistently in IndexedDB (`grok-transfer-cache`, store `cache`).

Entry shape: `{ key, value, savedAt, usedAt, hits, bytes, ttl }` — the TTL
travels with the entry (5 minutes for `/commits`, 1 hour for repo lists,
branches, trees and blobs), and every cache hit bumps `usedAt`/`hits` so the
cleaner can tell hot data from cold.

The cleaner (`cacheClassify`, pure and testable) judges in this order:

1. `empty` — no value or zero bytes;
2. `expired` — `now - savedAt > ttl`;
3. `too big` — over 512 KB for a single response;
4. `old` — least-recently-used entries, dropped until the kept total is back
   under the 1.5 MB high-water mark (hard cap 3 MB).

`cacheClean()` applies that plan, records run statistics (`cacheRuns`:
sweeps, removed entries and bytes), and refreshes the Vault line. It is
called after every cache write, from the minute self-check, and by the
**Clean data cache** button; **Clear data cache**, sign-out and the start of
any push empty it entirely.

## Diagnostics (storage manager)

- "vault tiers: 5 GB included, 9 GB as the $1 upgrade"
- "storage manager plans clean-up oldest first"
- "sizes reach gigabytes for big backups"
- "vault is set up for…"

## Future work

- Per-item pinning so important backups are never evicted.
- Streaming writes (Blob parts) for files larger than a few MB.
- Compression (the zip writer already shows the byte-level pattern) for text
  backups.
- Background export to a GitHub repository as an off-device copy.

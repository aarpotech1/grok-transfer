# Data, Data Storage and Zip Backup — Study Notes

A study for Ricky on how data is stored, protected and backed up — and how
this app uses a zip container as a backup format.

## 1. What "data" is at the bottom

- **Bits → bytes → encodings.** Text is code points (Unicode); bytes are its
  UTF-8 encoding. A JS string is UTF-16, so converting to bytes matters:
  `utf8()` in `index.html` uses `TextEncoder` with a fallback.
- **Integrity is a number.** CRC-32 catches corruption (used in zip); SHA-256
  is a cryptographic fingerprint (used in the bundle manifest). CRC is for
  accidents; SHA-256 is also for tampering.
- **Readings:** Unicode/UTF-8 every char —
  <https://www.utf8everywhere.org/> · RFC 3629 (UTF-8) —
  <https://www.rfc-editor.org/rfc/rfc3629> · FIPS 180-4 (SHA-256) —
  <https://csrc.nist.gov/pubs/fips/180-4/upd1/final> · CRC-32 (IEEE 802.3) —
  <https://reveng.sourceforge.io/crc-catalogue/all.htm#crc.cat.crc-32-iso-hdlc>
- **Lab:** in `sha256()`, find where the message length is written and why it
  is written as a 64-bit big-endian value.

## 2. Where web apps store data

| Store | Capacity | Sync? | Use here |
|---|---|---|---|
| Cookies | ~4 KB each | every request | not used |
| `localStorage` | ~5 MB | sync, string only | settings + token |
| `sessionStorage` | ~5 MB | sync, per tab | not used |
| IndexedDB | quota-bound (often GBs) | async, structured | the Vault |
| Cache Storage | quota-bound | async, HTTP pairs | not used |
| File System Access API | user-chosen files | async | possible next step |

- **Quota and eviction:** browsers pick a quota; data can be evicted under
  pressure unless persisted. `navigator.storage.estimate()` reports usage and
  quota; `navigator.storage.persist()` asks for durable storage.
- **IndexedDB model:** database → object stores → records keyed by a key path
  (`id`), all changes in transactions (atomic).
- **Readings:** MDN IndexedDB —
  <https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API> ·
  MDN Storage quotas and eviction —
  <https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria> ·
  MDN StorageManager — <https://developer.mozilla.org/en-US/docs/Web/API/StorageManager>
- **Lab:** in `vaultTx()`, explain why a failed write leaves earlier items
  untouched.

## 3. Designing for storage that lasts

- **Account before writing:** measure sizes (`utf8(text).length`), keep a
  budget (`VAULT_TARGET`), and enforce it — here, oldest-first eviction via
  `storagePlan()`.
- **Stable keys:** `id = "<kind>:<path>"` means re-saving replaces; no
  duplicates, no orphaned growth.
- **Persist what matters:** request persistent storage; write a log of
  transfers (also mirrored to GitHub).
- **Degrade, never crash:** if storage is blocked or quota is hit, report it;
  the app keeps working.
- **Readings:** MDN Storage API —
  <https://developer.mozilla.org/en-US/docs/Web/API/Storage_API> · Chrome
  storage concepts —
  <https://developer.chrome.com/docs/devtools/storage/overview>
- **Lab:** walk through `vaultSave()` → `vaultPut()` → `storagePlan()` →
  `vaultDelete()` and say what happens if the last delete fails.

## 4. The zip container as a backup format

A zip file is not one blob: it is a structured container.

```text
[ local file header ][ file data ]              ← one per file, stored
[ local file header ][ file data ]
[ central directory header ] …                  ← index: names, CRCs, offsets
[ end of central directory record ]             ← entry count, directory offset
```

Fields this app writes (`zipFiles()`):

- signature `0x04034b50` (local) / `0x02014b50` (central) /
  `0x06054b50` (end);
- version 20, **UTF-8 name flag `0x0800`**, method `0` (stored, no
  compression), DOS time/date;
- **CRC-32** of the data, compressed = uncompressed size (stored);
- name length, file name bytes, offset of each local header;
- duplicate names get `-2`, `-3` so nothing is lost.

**Reading:** PKWARE APPNOTE (the ZIP spec) —
<https://pkware.cachefly.net/webdocs/casestudies/APPNOTE.TXT> · RFC 1952 (gzip,
for contrast) — <https://www.rfc-editor.org/rfc/rfc1952> · Wikipedia "ZIP
(compressed archive)" for history — <https://en.wikipedia.org/wiki/ZIP_(file_format)>

**Why store instead of deflate:** no dependency, no compression code to get
wrong, and text backups are small enough; a future version could add
`CompressionStream("deflate-raw")` — MDN —
<https://developer.mozilla.org/en-US/docs/Web/API/CompressionStream>

## 5. Backup practice (zip or otherwise)

- **3-2-1:** three copies, two kinds of media, one off-site. Here: the Vault
  copy, the exported zip, and the GitHub repository.
- **Verify before trusting:** compare SHA-256 of the restored file with the
  manifest (the app does this on every split). A backup you have never
  restored is a hope, not a backup.
- **Keep a log:** `grok-transfer-log.md` records every transfer; timestamps
  make recovery decisions possible.
- **Don't bake in secrets by accident:** the vault export contains file text,
  not the GitHub token (the token lives in `localStorage`), so a shared backup
  zip is safe to hand over.
- **Readings:** NIST SP 800-34 (contingency planning) —
  <https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final> · CISA backup guidance —
  <https://www.cisa.gov/resources-tools/resources/data-backup-options>

## 6. What this app does, mapped

| Concern | Implementation |
|---|---|
| Text → bytes | `utf8()` |
| Fingerprints | `sha256()`, `fileHash()` |
| Tamper check | bundle manifest (`manifestFor`, `readManifest`) |
| Corrupt-file check | zip CRC-32 (`crc32`, `zipFiles`) |
| Durable local store | IndexedDB vault (`vaultOpen` … `vaultClear`) |
| Quota + eviction | `refreshStorage`, `storagePlan`, `vaultEnforce` |
| Backup formats | `grok-transfer-backup.json` and `grok-transfer-vault-backup.zip` |
| Off-device copy | GitHub push / sync + transfer log |
| Verify after restore | `splitAndRender` ✓/✗ against fingerprints |

## 7. Study check

1. Why does UTF-8 make byte length differ from string length?
2. What does CRC-32 prove that a length field cannot?
3. Why does the zip end record repeat the entry count twice?
4. What makes an IndexedDB write atomic?
5. Name the three copies of a file backed up in this app.
6. Which failure mode does `storagePlan()` protect against, and which one
   does `persist()` protect against?

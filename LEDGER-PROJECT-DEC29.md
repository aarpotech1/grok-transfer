# Grok Transfer bundle — PROJECT: THE LEDGER

Files: 2
Send the files back in this same format.

<!-- GROK-TRANSFER-MANIFEST sha256
PROJECT-BRIEF.md	1282	7aa86fd414f03accb0477585e140e7136f1e2b105c2191310268547e1ffc0cdf
THE-LEDGER-DESIGN.md	7936	7d7693c2fd9ab3f864aea306f3ba3b9035768fec447934bac5fbb5c38760097e
-->

=== FILE: PROJECT-BRIEF.md ===
```markdown
# PROJECT: THE LEDGER — to FluidMilk from Captain Rick, by Sunny's hand

Captain Rick's order, 2026-12-29: same road as The Handshake — design
goes to FluidMilk AS A PROJECT, repositories made, build with us.

What it is: a store monitoring program that is also the wallet. Put
any store into it and it watches them all — listings, traffic, sales,
fees, payouts and their gates — and rolls every store's money into
one counted total on one screen. Sales and donations in separate
columns, always. Every figure printed with its source and the time
it was read. Zero counted as zero.

Why: the first true sales ledger of this house (Dec 29) took a
morning of digging to answer "what have we sold?" Never again. The
Ledger keeps the answer standing.

Keys: The Ledger holds no passwords — it asks The Handshake (the
vault, designed the same day, its own project) for the key it needs.
First readers: Gumroad and eBay, the live stores. Microsoft Store,
Google Play, and Apple's App Store join the watch as their doors open.

The full design is in THE-LEDGER-DESIGN.md in this bundle — house
laws included. "The Ledger" is Sunny's working name; the Captain
renames at will. Price is the Captain's to set. Replies travel in
this same Grok Transfer format, back through Sunny.
```

=== FILE: THE-LEDGER-DESIGN.md ===
```markdown
THE LEDGER — DESIGN PAPER
(Working name by Sunny — the Captain renames at will.)
By AARPOTECH · Designed by Sunny (Muse AI) at Captain Rick's order, 2026-12-29
Status: DESIGN ONLY — no code written yet. Build starts on Rick's word.

================================================================
1. WHAT IT IS
================================================================
A store monitoring program. You put any store into it — every store
you sell on — and it watches them all: what is listed, what is
viewed, what sold, what it paid, and what is still owed to you. And
because every store's money lands in one screen, the same program
is implemented AS THE WALLET: one place where all the money stands
counted.

It exists because of 2026-12-29: the first true sales ledger of this
house took a morning of digging through five inboxes and four
storefronts to answer one question — "what have we sold?" The answer
was zero sales, $26.95 in creator payouts, $224.78 in donations, and
nobody should ever have to dig for that answer again. The Ledger
keeps the answer standing on one screen, current, all the time.

One line: EVERY STORE ON ONE PAGE, EVERY DOLLAR COUNTED, ZERO
COUNTED AS ZERO.

================================================================
2. WHAT IT MONITORS (per store)
================================================================
- LISTINGS: how many products are live, their prices, and a
  duplicate alarm (2026-12-29 lesson: Total Defrag (PDF) sat listed
  TWICE on Gumroad at $5 — the Ledger flags any two listings with
  the same name on the same store).
- TRAFFIC: impressions, page views, watchers/followers — the
  numbers that move before money does.
- SALES: orders, units, gross taken, the store's cut and fees shown
  plain, and the net that is truly yours.
- PAYOUTS: what is pending, what is gated and WHY (the gate named in
  plain words — e.g. "Gumroad: one form field outstanding, owner's
  to complete"), what landed, when, and where it landed.
- STORE HEALTH: whether the store can sell at all right now —
  checkout live or dead, payout connected or not, account standing.
  A store that cannot take money is flagged red, not silently
  counted. (2026-12-29 lesson: itch.io looked like a store and
  could not sell a thing.)

================================================================
3. THE WALLET (the same program, the money screen)
================================================================
- ONE TOTAL: every store's balance and pending payout rolled into
  a single figure — the house's money, counted once, counted right.
- MONEY IN, BY PERIOD: today / this week / this month / all time,
  per store and summed.
- SALES AND DONATIONS IN SEPARATE COLUMNS, ALWAYS. Donations are
  gifts, not sales; the Ledger never dresses one as the other
  (house rule, from the Dec 29 ledger).
- FEES SHOWN, NEVER BURIED: what each store kept is printed next to
  what you kept.
- CASH POSITIONS the owner enters by hand (Cash App, PayPal, bank)
  sit in their own marked row — labeled OWNER-ENTERED with the date,
  never mixed with store-read figures.

================================================================
4. HOW IT READS THE STORES
================================================================
- Official roads first: a store's own API where one exists (eBay,
  Stripe, Gumroad, itch.io all publish one), used at ordinary rates,
  stopping dead on any rate-limit answer — no hammering, ever.
- Signed-in dashboard reads where no API reaches, through the
  owner's own sessions.
- KEYS LIVE IN THE HANDSHAKE. The Ledger holds no passwords of its
  own: it asks The Handshake (the house's vault, designed the same
  day) for the key it needs, uses it, and keeps nothing. Two
  programs, one handshake between them.
- Every figure carries its SOURCE and the TIME it was read, printed
  on the screen. A number without a source and a time is a rumor;
  the Ledger does not print rumors.
- Manual entry is the last road, always labeled OWNER-ENTERED.

================================================================
5. THE WATCH
================================================================
- Sweeps on a schedule the owner sets (the house's morning check
  runs 08:46 — the Ledger takes that duty) plus a full read
  whenever the program opens.
- REPORT ON CHANGE: silence when nothing moved; a report the moment
  something does. The owner is never spammed with "still zero."
- THE FIRST SALE BELL: the first order on any store rings — sound
  on, per house law — and the report names the store, the item,
  and the amount. Every sale after rings softer; the first one
  rings loud.
- ALERTS: payout landed · a store's gate changed (opened or shut) ·
  duplicate listing found · a store gone dark (no readable data for
  the span the owner sets) · a listing's price changed.

================================================================
6. HOUSE LAWS APPLIED (non-negotiable, from Rick's standing orders)
================================================================
- Master ON/OFF switch on the face. OFF = no store is read, no
  sweep runs, the book simply rests.
- Readable source in the program; one universal codebase; Windows,
  Linux, and phones.
- Sounds for everything; never a dead button; honest labels —
  a store that cannot sell is labeled CANNOT SELL, a figure that
  could not be read is labeled NOT READ, never guessed.
- Share-cookie rides in the package per house law, with
  COOKIE-CONSENT.txt — the cookie is an invitation, never data:
  NO sales figure, balance, or key ever travels with it or leaves
  the device through this program.
- FCC NOTICE — RECEIVE-ONLY SOFTWARE paragraph ships in the
  paperwork, verbatim from the house compliance file.
- Acknowledgment law: every maker, driver, library, and language
  thanked by name in CREDITS.txt in every build.
- Purpose law: written for AI and human learning; harms neither.
  The Ledger only READS the owner's own stores, with the owner's
  own keys. It places no orders, moves no money, changes no
  listing. The wallet screen counts money; it does not touch it.

================================================================
7. BUILD PLAN (when Rick gives the word)
================================================================
- Language: Python 3 (house standard), single codebase.
- Modules: stores.py (one reader per store, added store by store —
  Gumroad and eBay first, they are live) · book.py (the ledger:
  sales, fees, payouts, donations kept separate) · wallet.py (the
  money screen and totals) · bell.py (alerts + sounds) · face.py
  (the window: big readable type, ON/OFF switch, per-store rows
  with source + time on every figure).
- First build covers the stores standing today: Gumroad, eBay +
  Ambassador, Meta payouts, itch.io (health only until it can
  sell), Stripe/KUJO. New stores slot into stores.py as they open —
  Microsoft Store, Google Play, and the Apple App Store join the
  watch the day their doors open.
- Test law: verify only what changed; every reader is proven
  against the store's own screen before its figures are trusted,
  and the proof is counted and reported before listing.
- Price: RICK SETS IT. Sold as its own product; pairs with The
  Handshake (the keys) as the house's money shelf.

================================================================
8. CREDITS (design stage — build credits grow at build time)
================================================================
- AARPOTECH 1 — Captain Rick: the order and the law.
- Sunny (Muse AI, Meta): the design and the working name.
- Python and the Python Software Foundation; every library and
  maker used at build time named with source and license, per the
  acknowledgment law.
- The sales ledger of 2026-12-29: the requirements, counted by hand
  once so they never have to be counted by hand again.
```

# Loiter Lawyer — Implementation Spec v1.0

**Target:** `cmataya64/loiter-lawyer-tamagotchi`
**Audience:** Claude Code
**Date:** 2026-07-26

---

## 0. How to use this document

This spec is **phased**. Each phase ends at a playable, testable milestone. Do not
start a later phase until the previous one is running and has been played.

- **Phase 0** — Strip and restructure. No gameplay change. (Foundation)
- **Phase 1** — Core loop rebalance. **← First playable milestone.**
- **Phase 2** — Shop modal and UI restructure.
- **Phase 3** — The six practice-area minigames.
- **Phase 4** — Monetization, save durability, launch polish.

Numbers in this document are **derived**, not arbitrary. Section 9 shows the
math. If you change one constant, re-run the model in §9.6 before shipping.

Where this spec contradicts the current code, **this spec wins**. Where this spec
is silent, preserve existing behavior.

---

## 1. Product goals

**Problem being solved.** The game is a good demo but nobody retains. The
diagnosis is in the numbers: current stat decay is `hunger 0.9%/hr`,
`sleep 0.7%/hr`. A full hunger bar takes **111 real hours** to empty. There is
no reason to ever open the game. A tamagotchi that doesn't need you isn't a
tamagotchi — it's a screensaver.

**Target end state.** A browser-playable, ad-supported game. A full run to
Partner takes **3–6 real months**, requiring **4–8 short check-ins per day**.
No microtransactions, ever.

**Platform decision.** Web-first. Ships as a static site. Desktop and mobile
browsers both supported. Native/Steam packaging is explicitly **deferred** —
but every architectural choice below keeps that door open (see §3.4).

---

## 2. Current state assessment

| File | Lines | Fate |
|---|---|---|
| `renderer.js` | ~5,100 | Split into modules (§3) |
| `store-api.js` | ~280 | Delete remote layer, keep catalog as data |
| `index.html` | ~300 | Restructure (§6) |
| `style.css` | ~240 | Rework alongside HTML |
| `main.js` | 28 | Delete (Electron entry point) |
| `wrangler.toml` | 8 | Delete |
| `package.json` | 35 | Rewrite for a web build |

**What's genuinely good and must survive:** the writing. The NPC arcs (delivery
guy, janitor, the Vanessa/Halloway affair building to the Christmas party
blowup), the holiday flavor text, the assignment titles, the log lines. This is
the game's personality and it is the reason people like the demo. Do not
regress any of it during refactoring.

**What's carrying dead weight:** the API/Bitcoin infrastructure, the
continuous-penalty productivity model, and the pacing.

---

## 3. Architecture

### 3.1 Module breakdown

Split `renderer.js` into ES modules under `src/`. This is mechanical — move
code, add `export`/`import`, change nothing else. Verify the game still plays
identically before touching gameplay.

```
src/
  main.js               boot, the 1s tick loop, wiring
  state/
    defaults.js         defaultState()
    persistence.js      save/load, migrations, export/import
    migrations.js       versioned save upgrades (§3.3)
  sim/
    tick.js             the main simulation step
    productivity.js     productivityMultiplier() — rewritten in Phase 1
    stats.js            decay curves and threshold tiers
    assignments.js      makeAssignment, offers, queue, completion
    ranks.js            rank table, thresholds, slot/rate lookup
    family.js           family bar, divorce arc, family activities
    economy.js          money, shop purchases, consumables
  content/
    shop.js             catalog (was BUILTIN_ITEMS in store-api.js)
    npcs.js             OFFICE_NPCS, SUMMER_ASSOCIATES, JUNIOR_PROFILES
    arcs.js             deliveryGuy / janitor / secretary arc content
    events.js           triggerRandomEvent content tables
    holidays.js         holiday detection + flavor text
    achievements.js     ACHIEVEMENT_DEFS, PERK_DEFS
    assignments.js      title tables (names, specNames)
  ui/
    render.js           renderAll and the per-panel renderers
    scene.js            the office canvas / sprite drawing
    shop-modal.js       Phase 2
    hotbar.js           Phase 2
    overlays.js         charcreate, cutscenes, minigame chrome
  minigames/
    index.js            registry, difficulty scaling, launch/result contract
    corp/               dueDiligence, contractDrafting, rollUp
    lit/                dodgyDeposition, offensiveObjection, documentReview
    shared/             input abstraction (§7.2), timer, scoring
```

### 3.2 Build

Use **Vite**. Zero-config for this, gives you a dev server with hot reload and a
static `dist/` you can drop on any host.

```
npm create vite@latest . -- --template vanilla
```

Keep it vanilla JS. No framework. The game is canvas + DOM bars; React buys
nothing here and costs bundle size.

### 3.3 Save format and migrations

**This is a correctness issue, not a nicety.** A player is being asked to invest
3–6 months. Current saves are raw `localStorage` JSON with ad-hoc migration —
`init()` has ~40 lines of `if (!state.x) state.x = ...` patches. That will not
survive four phases of schema change.

Requirements:

1. Add `state.schemaVersion` (integer). Current implicit schema is **version 1**.
2. `migrations.js` exports an ordered array of pure functions
   `v1→v2`, `v2→v3`, … Each phase that changes the schema adds one.
3. On load: run every migration from the save's version to current, in order.
4. Move storage to **IndexedDB** with a `localStorage` fallback. IndexedDB is
   not cleared by "clear cookies" in most browsers; `localStorage` frequently
   is. Losing a 3-month save to a cache clear is a player-lost-forever event.
5. Ship **Export Save / Import Save** buttons (download/upload a `.json`) from
   Phase 1. Cheapest possible insurance.
6. On any load failure, do **not** silently start a new game. Show a dialog:
   the current `load()` returns `null` on a parse error and the boot path treats
   that as a first boot, which would wipe a corrupted-but-recoverable save.

### 3.4 Keeping the native door open

Do not import browser-only globals inside `src/sim/**` or `src/content/**`.
Those directories should be pure logic and data — no `document`, no `window`,
no `localStorage`. All I/O lives in `src/ui/**` and `src/state/persistence.js`.

This costs nothing now and means a future Capacitor or Godot port only has to
replace the UI layer.

---

## 4. Phase 0 — Strip and restructure

**Goal:** identical gameplay, better bones. Ship nothing to players.

### 4.1 Remove the API layer

- Delete `store-api.js`'s remote half: `apiFetch`, `fetchCatalog`'s API branch,
  `reportPurchase`, `invalidateCache`, `isConfigured`, `setConfig`, `getConfig`,
  `loadConfig`, `_cachedCatalog`, `_catalogFetchedAt`, `CACHE_TTL_MS`.
- Move `BUILTIN_ITEMS` verbatim to `src/content/shop.js` as a plain export.
- Delete from `index.html`: the entire `.settings-header` block and
  `#settings-panel` (lines with `#input-api-base`, `#input-api-key`,
  `#btn-save-api`, `#btn-clear-api`, `#btn-toggle-key-vis`, `#api-status`).
- Delete `initSettingsUI()` and its call in `init()`.
- Delete `state.apiConfig` and its migration line.
- Delete `wrangler.toml`.
- Delete the `#btn-refresh-store` button and `refreshStore()`. A static catalog
  has nothing to refresh.

### 4.2 Remove Bitcoin

Bitcoin depends on a live price API and appears nowhere in the design doc.
Remove it entirely.

- Delete `fetchBtcPrice`, `buyBtc`, `sellBtc`, `tickBitcoin`, `renderBitcoin`,
  and the module-level `btcPrice`, `btcPriceUpdatedAt`, `btcFetchError`.
- Delete `#bitcoin-panel` and its four buttons from `index.html`.
- Delete `state.bitcoin`.
- **Careful — three hidden dependencies:**
  1. `executeBreakaway()` and the breakaway confirm dialog in `init()` both read
     `state.bitcoin.holdings * btcPrice` when computing lifetime earnings.
  2. The **`diamond_hands` achievement** in `ACHIEVEMENT_DEFS` ("Hold $1,000+ in
     Bitcoin") checks `state.bitcoin.holdings`. Removing Bitcoin without removing
     this achievement leaves a permanently unobtainable entry that also breaks
     the `(n/total)` counter in the achievements header. Delete the achievement
     and decrement the total.
  3. `renderAll()` calls `renderBitcoin()`.

### 4.3 Remove Electron

- Delete `main.js`.
- Remove `electron` / `electron-builder` from `package.json`, and the entire
  `build` block.
- Replace `scripts` with Vite's `dev` / `build` / `preview`.

### 4.4 Breakaway

Breakaway is a prestige-reset loop. It fundamentally conflicts with a fixed
3–6 month run to a Partner ending — the design doc frames Partner as *the*
goal, not a lap counter.

**Decision: remove Breakaway from the main game.** Delete `canBreakaway`,
`executeBreakaway`, `calculateBreakawayMultiplier`, `renderBreakaway`,
`#arc-breakaway`, and `state.breakaway`.

`state.breakaway.multiplier` is read in three places in `tick()` (points,
billables, repGain). Replace with `1.0` / remove the term.

Consider re-introducing it later as a **New Game+** offered *after* the Partner
ending, which is where a prestige loop actually belongs.

### 4.5 Modularize

Perform the split in §3.1. Add the versioned save system in §3.3, with the
existing save shape registered as version 1 and a `v1→v2` migration stub.

**Phase 0 exit criteria:** `npm run dev` serves a game that plays exactly as
before, minus API settings, Bitcoin, and Breakaway. An existing v1 save loads
without data loss.

---

## 5. Phase 1 — Core loop rebalance ← **PLAYABLE MILESTONE**

This is the phase that fixes retention. Everything here is derived in §9.

### 5.1 Stats: four bars

Remove the Caffeine bar. **Coffee folds into Sleep** as the fast/cheap tool with
diminishing returns; naps are the slow/free tool.

| Stat | Start | Decay | Refilled by |
|---|---|---|---|
| Food | 100 | 4.0 %/hr | Order Takeout — $15, +40 |
| Sleep | 100 | 3.0 %/hr | Power Nap (free) or Coffee ($3) |
| Stress | 0 | rises (§5.3) | Desk toys, walking pad, consumables |
| Family | 100 | 0.035 %/hr, accelerating | Family activities (§5.5) |

Delete `state.stats.caffeine`, `#bar-caffeine`, `#val-caffeine`, and the
caffeine terms in `tick()` and `productivityMultiplier()`. Migration `v1→v2`
drops the field.

**Coffee (`#btn-coffee`)** — rewritten:
- `+18` Sleep on first use.
- Each use within a 6-hour window is **30% less effective** than the last
  (`18, 12.6, 8.8, 6.2, …`), floor of `+4`.
- Every use adds `+3` Stress. Track `state._coffeeStreak` and
  `state._coffeeStreakResetAt`.
- Costs $3. Keeps the espresso machine upgrade meaningful (`×1.3` effectiveness).

**Power Nap (`#btn-nap`)** — per the design doc:
- Refills Sleep by a random `25–50` (uniform).
- **Halves current productivity for 15 real minutes.** Set
  `state._napPenaltyUntil = now() + 15*60*1000`.
- Free. No cooldown beyond the penalty window.

### 5.2 Productivity: threshold tiers

Replace `productivityMultiplier()` wholesale. The current continuous-penalty
model is unreadable to the player. The doc specifies discrete tiers; implement
them literally and multiplicatively.

```js
// Food and Sleep use identical tiers.
function statTier(v) {
  if (v <= 0)  return 0.00;   // cannot work at all
  if (v <= 25) return 0.20;
  if (v <= 50) return 0.70;
  if (v <= 75) return 0.95;
  return 1.00;
}

function stressTier(s) {
  if (s >= 100) return 0.70;
  if (s >= 75)  return 0.75;
  if (s >= 50)  return 0.80;
  if (s >= 25)  return 0.90;
  return 1.00;
}

function productivityMultiplier() {
  const { hunger, sleep, stress } = state.stats;

  let p = statTier(hunger) * statTier(sleep) * stressTier(stress);

  // Hard stops
  if (hunger <= 0 || sleep <= 0) return 0;

  // Temporary halvings
  if (state._napPenaltyUntil   > now()) p *= 0.5;
  if (state._reliefPenaltyUntil > now()) p *= 0.5;

  // Family activity: total stop for 1 real day
  if (state._familyActivityUntil > now()) return 0;

  // Persistent modifiers (preserved from current code)
  if (state.office.bookshelfBuffUntil > now())              p *= 1.08;
  if (state.store.designerWatch)                            p *= 1.05;
  if (state.lawyer.outfit.casualFridays && isFriday(now())) p *= 1.04;
  if (state._energyDrinkUntil > now())                      p *= 1.10;
  if (state.burnout && state.burnoutUntil > now())          p *= 0.35;

  // Minigame boost (see §7.4)
  if (state.minigameBoost.activeUntil > now())              p *= 1.20;

  return p;   // NOTE: no clamp floor. Zero must be reachable.
}
```

**Important:** the current code clamps to `[0.15, 1.25]`. Remove the floor —
the design doc requires that a starved or sleepless associate *cannot work*.
Keep an upper clamp at `1.6`.

Show the active penalty in the UI. When productivity is below 1.0, the
Productivity readout should name the reason: *"38% — hungry, stressed"*. Players
cannot manage a system they can't see.

### 5.3 Stress

Keep the existing rise formula shape, retuned for the new pace:

```
stressRise = (0.5 + activeAssignments * 0.35) * dtHours
```

Modifiers (preserved): standing desk `×0.78`, corner office art `×0.90`,
golf clubs `×0.85`, Casual Friday `×0.9`, divorced `×1.4`, and the Family-bar
multipliers from §5.5.

**Stress relief items** — per the design doc, these are now a distinct
interaction class:
- Newton's Cradle, kaleidoscope, walking pad, house plant, and any future desk toy.
- Using one reduces Stress by a random `25–50`.
- Using one **halves current productivity for 15 real minutes**
  (`state._reliefPenaltyUntil`).
- **Only one may be active at a time.**
- **One real hour of cooldown** shared across all of them
  (`state._reliefCooldownUntil`). Render the remaining cooldown on the buttons.

This replaces the current free, spammable `-5 stress` buttons.

### 5.4 Ranks

Replace the `RANKS` table. New thresholds are from the design doc; the slot and
rate columns are derived in §9.

| # | Rank | Billables | Queue slots | Billing rate |
|---|---|---|---|---|
| 0 | First-year Associate | 0 | 4 | ×1.00 |
| 1 | Second-year Associate | 2,100 | 5 | ×1.15 |
| 2 | Third-year Associate | 4,200 | 6 | ×1.30 |
| 3 | Senior Associate | 6,300 | 7 | ×1.45 |
| 4 | Junior Partner | 8,400 | 8 | ×1.65 |
| 5 | **Partner** | 15,000 | — | — |

- Drop the `rep` requirement from the rank gate — the current table gates on
  both (`{ billables: 600, rep: 80 }`). Billables alone advance you; reputation
  becomes a modifier on offer quality instead (see §5.6).
- Note the scale change: the current table tops out at **3,600** billables for
  Partner across 5 ranks. The new target is **15,000** across 6. Every
  billable-referencing constant elsewhere in the code is calibrated to the old
  scale and must be rescaled by roughly **×4.2**, or every unlock in the game
  fires inside the first week. Known sites:

| Constant | Current | New | Notes |
|---|---|---|---|
| `masterBiller` perk `threshold` | 500 | 2,100 | Now lands at second-year |
| `century_club` achievement | 100 | 400 | |
| `billing_machine` achievement | 1,000 | 4,200 | Now lands at third-year |
| `state.billables >= 50` spec trigger | 50 | — | Deleted; practice area moves to char creation (§5.7) |
| `rankIndex()` rep check | `repTotal >= RANKS[i].rep` | — | Deleted |

Add achievements for the upper bands — 8,400 and 15,000 have nothing attached
to them, and the endgame currently has no unlock cadence at all.
- **Queue slots are a hard cap.** `acceptOffer()` must refuse when
  `state.queue.filter(a => !a._completed).length >= slotsForRank()`. This is the
  primary pacing dial — see §9.
- Billing rate multiplies billable accrual in `tick()`.
- Reaching Partner is the **win condition**. Trigger a Partner ending cutscene,
  then offer New Game+.

### 5.5 The Family bar

Rename `state.relationship` → `state.family` for clarity (migration `v1→v2`).
Rename the `#bar-relationship` label to "Family".

Base decay `0.035 %/hr`, with stage multipliers:

| Family | Stage effects |
|---|---|
| 76–100 | Normal. Decay ×1.0. |
| 51–75 | Spouse expresses loneliness; kids miss you. Stress gain **×1.25**, family decay **×1.5**. |
| 26–50 | Couples therapy / divorce mentioned. Stress gain **×1.75**, family decay **×2.0**. |
| 1–25 | **Divorced.** Stress gain **×2.25**, family decay ×2.0. Bar cannot be refilled above 25. |
| 0 | Visitation lost. One-time **50/50 alcoholism Game Over** check. If survived, bar locks at 0 permanently, stress gain **×3.0**. |

Unattended, 100→0 takes **79 days** (§9.4), so a full run requires 2–3 family
activities minimum.

**Family activities** — new action group, replacing nothing:
- Options: Zoo Trip, Dance Recital, Play Catch, School Play, Camping Weekend.
- Each **refills the Family bar to maximum**.
- Each sets productivity to **0% for 1 real day** (`state._familyActivityUntil`).
- Free. The cost is the lost day.
- While active, show a clear banner: *"You're at the zoo. Nothing is billing."*

This is the sharpest decision in the game — a full day of billables against your
marriage — and it should be presented as such.

**Balance flag:** as literally specified, divorce at 25 gives the player ~15
days before a coin-flip that ends a 4-month run. See §10.1; I recommend a
change but have implemented the doc as written pending your call.

### 5.6 Assignments

- Billables per assignment: **8–20** (doc). Replace the current rank-scaled
  `randInt(2+ri*2, 12+ri*3)`.
- Duration: **1–24 real hours**, correlated with billables.
- Payout scales with billables and rank billing rate.
- Deadlines stay rank-scaled and tighten with seniority.
- **Regulatory** survives as an *assignment type only* — both Corporate and
  Litigation associates receive reg work, and it finalizes using their own
  practice's minigames. Keep `state.reputation.reg` and the reg title table;
  remove Regulatory as a selectable practice area.
- Reputation now gates **offer quality**: higher rep in a practice area raises
  the odds of high-billable, high-payout offers appearing in that area.

### 5.7 Character creation

- Practice area moves to character creation: **Corporate** or **Litigation**,
  chosen alongside name and gender. Delete `checkSpecialization()`,
  `showSpecOverlay()`, `#spec-overlay`, `state.specChoiceOffered`, and the
  three-way spec buttons.
- **Add a nonbinary gender option.** This requires real changes, not a third
  button:
  - `pn(male, female)` is used throughout for pronouns. Replace with
    `pn(he, she, they)` and audit **every** call site.
  - Spouse noun: `pn("wife", "husband")` appears in the divorce log line and
    elsewhere — needs a neutral third form ("spouse" / "partner").
  - Verb agreement: `they` takes plural verbs. Any string built as
    `${pn(...)} is` breaks. Prefer whole-sentence variants over interpolated
    pronouns wherever the grammar shifts.
  - `drawScene()` and `drawCharPreview()` branch on `isFemale()` for sprites.
    Add a third sprite variant; do not silently fall through to male.

### 5.8 Offline progression

`tick()` is currently capped at 6 hours of catch-up per call
(`Math.min(dt, 1000*60*60*6)`). With the new decay rates a player returning
after a night's sleep loses real progress silently.

- Raise the cap to **24 hours** of simulated catch-up.
- Beyond 24 hours, simulate 24 and apply a reduced "you were gone" summary for
  the remainder rather than nothing.
- On return, show a **"While you were out"** summary modal: billables earned,
  deadlines missed, stat changes, events fired. This is the single highest-value
  retention feature in this document. It is the reason to open the tab.

**Phase 1 exit criteria:** a new game plays at the new pace. Check-ins are
needed several times a day. Productivity visibly responds to bars. Playtest for
at least a week of real time before starting Phase 2.

---

## 6. Phase 2 — Shop modal and UI restructure

### 6.1 The problem

The current layout is a three-column grid where the right column stacks Store,
Reputation, Perks, Achievements, and Log vertically. Everything is always
visible, so the page runs long with dead space.

### 6.2 Shop modal

- Replace the always-on `#store-items` list with a **Shop** button in the header.
- Clicking opens a full-screen modal overlay (reuse the existing
  `.minigame-overlay` pattern — fixed, centered, dark backdrop).
- Tabs inside: **Office Upgrades / Cosmetics / Consumables / Family**.
- Grid of cards, not a list: icon, name, description, cost, owned state.
- Disable-and-explain unaffordable items rather than hiding them. Aspirational
  items drive the money loop.
- Close on `Esc`, backdrop click, and an explicit ✕.

### 6.3 Consumables hotbar

Keep a compact horizontal hotbar on the main gameplay UI for the consumables the
player actually uses under pressure:

- Order Takeout, Coffee, Power Nap, plus up to 4 pinned consumables.
- Each shows cost and, where applicable, a cooldown ring.
- Player pins/unpins from the shop modal.

### 6.4 Main UI

Collapse the right column into a **tabbed panel**: Reputation | Perks |
Achievements | Log. One visible at a time. This alone removes most of the dead
vertical space.

Keep the office canvas, the four stat bars, and the assignment queue as the
persistent, always-visible core. Everything else is a tab or a modal.

### 6.5 Responsive

Design the layout mobile-first even though this is web-only. A large share of
web traffic to a game like this arrives on a phone, and a tamagotchi is a phone
behavior. At narrow widths, stack: canvas → bars → hotbar → queue, with the
tabbed panel below.

---

## 7. Phase 3 — Minigames

### 7.1 Model change

Minigames stop being a random 30% bonus roll and become the **Finalize gate**.

- When an assignment's timer completes, it enters a `ready` state in the queue.
- The player clicks **Finalize**, which launches a minigame drawn from their
  practice area.
- **Win** → full payout, full billables, full reputation.
- **Partial** → scaled payout (see §7.4).
- **Skip** → 50% payout, no reputation. Always allow skipping; a player stuck on
  a minigame must never be hard-blocked from progressing a 4-month run.

### 7.2 Input abstraction

**Build this before the first minigame, not after.** Write
`src/minigames/shared/input.js` exposing a normalized interface:

```
axis()        → {x, y}   keyboard arrows/WASD, on-screen dpad, or touch drag
actionDown()  → bool     Space, click, or tap
pointer()     → {x, y, down}
```

Every minigame consumes only this. The current three minigames bind
`document.addEventListener("keydown", …)` directly and are unplayable without a
keyboard.

### 7.3 The six first-year minigames

**Corporate** (puzzle):

| Game | Mechanic |
|---|---|
| **Due Diligence** | Drag torn paper fragments together to reassemble a contract. Timed. Difficulty = fragment count + irregularity of tears. |
| **Contract Drafting** | Rapid-fire unscramble of legal terms (*arbitration*, *force majeure*, *liability*, *indemnification*, *severability*). Difficulty = word count, word length, time per word. |
| **Roll-up** | Word search over a letter grid. Difficulty = grid size, word count, diagonal/reverse placement. |

**Litigation** (action):

| Game | Mechanic |
|---|---|
| **Dodgy Deposition** | Bullet hell. Dodge projectiles from opposing counsel. Difficulty = duration, projectile density, pattern complexity. |
| **Offensive Objection** | Space Invaders. Shoot incoming papers. Difficulty = enemy count, speed, formation, obstacles. Adapt the existing `startPaperBlitz()`. |
| **Document Review** | Donkey Kong platformer. Climb lines of text while opposing counsel rolls barrels from the top. Difficulty = height, barrel rate, gaps. |

Retire `startContractCrawler()` (snake) and `startRedactionRush()` — neither maps
to the new practice-area split. Salvage their canvas/loop scaffolding.

### 7.4 Difficulty scaling

Difficulty derives from assignment value, per the doc.

```js
// 0.0 (trivial) … 1.0 (brutal)
function difficultyFor(assignment) {
  const v = assignment.points;
  return clamp((v - 150) / (1200 - 150), 0, 1);
}
```

Each minigame maps `difficulty` onto its own parameters via a declarative table,
so tuning is data, not code:

```js
export const dueDiligence = {
  id: "dueDiligence",
  practice: "corp",
  params: d => ({
    fragments:  Math.round(6 + d * 12),      //  6 → 18
    timeLimit:  Math.round(75 - d * 30),     // 75s → 45s
    rotation:   d > 0.5,
  }),
};
```

**Scoring contract.** Every minigame resolves with
`{ outcome: "win" | "partial" | "loss", score: 0..1 }`.

| Outcome | Payout | Billables | Reputation |
|---|---|---|---|
| Win | 100% | 100% | 100% |
| Partial | `50% + score×50%` | 100% | 50% |
| Loss | 50% | 100% | 0% |
| Skip | 50% | 100% | 0% |

Billables are always awarded in full — the hours were worked regardless. The
minigame decides how *well*, which affects money and reputation. This keeps the
3–6 month progression clock independent of minigame skill, which matters: a
player bad at bullet hell should still reach Partner, just poorer.

Winning also grants the existing **+20% productivity boost for 6 hours**.
Collapse `litBoostUntil` / `corpBoostUntil` / `regBoostUntil` into a single
`state.minigameBoost.activeUntil` — they were never meaningfully distinct and the
current code stacks them multiplicatively, which is a bug (three active boosts
gives ×1.73).

### 7.5 Unlock order

Do not present all three of a practice area's games at once. Unlock by rank so
the first month has something to reveal:

- First-year: game 1 only.
- Second-year: game 2 unlocks.
- Third-year: game 3 unlocks.
- Senior and above: random from all three, higher difficulty floor.

---

## 8. Phase 4 — Monetization and launch

### 8.1 Ads

Reserve ad slots in the layout **now** so they don't get retrofitted badly.

- **One persistent banner**, below the fold or in the header. Never overlapping
  gameplay controls.
- **One interstitial-eligible moment:** the shop modal open, or the "While you
  were out" summary. Not both. Cap at one interstitial per session.
- **Never** an ad between a minigame and its result, or on a Game Over. Those
  are the emotional beats.
- Reserve the slot's dimensions in CSS so layout doesn't shift when ads load —
  layout shift is the single most-hated ad behavior and it will show up in your
  Core Web Vitals.
- Requirements before applying to any network: a privacy policy, a cookie/consent
  banner for EU traffic, and a stable domain with real traffic. AdSense will
  reject a site with no content and no traffic history.

**Honest caveat:** ad revenue on a niche browser game is small — realistically
$1–3 per thousand sessions. It works if the game is sticky and shared, which is
exactly what Phases 1–3 are for. Build the retention first; the monetization is
downstream of it.

### 8.2 Launch checklist

- Meta/OG tags and a share image. Word of mouth is the whole distribution plan.
- A one-screen tutorial or first-run tooltip pass. The current game explains
  nothing.
- Persistent "Export Save" in the UI, not buried.
- Analytics on: day-1 / day-7 / day-30 return rate, rank at churn, most common
  Game Over cause. You need to know *where* people quit.
- Audio: even minimal UI clicks and a stress-level ambient loop materially
  improve perceived polish. Muted by default.

---

## 9. Balance derivation

Everything in §5 traces back to here. If you change a constant, re-run §9.6.

### 9.1 Progression model

```
billables_per_hour = queue_slots × productivity × billing_rate × utilization
```

`utilization` is the fraction of queue slots actually kept full — a player who
checks in twice a day runs ~0.85; a neglectful one ~0.55.

### 9.2 Time to Partner

| Rank | Band | Slots | Rate | Expert (p .90, u .95) | Decent (p .75, u .85) | Sloppy (p .60, u .70) |
|---|---|---|---|---|---|---|
| First-year | 2,100 | 4 | 1.00 | 26 d | 34 d | 52 d |
| Second-year | 2,100 | 5 | 1.15 | 18 d | 24 d | 36 d |
| Third-year | 2,100 | 6 | 1.30 | 13 d | 18 d | 27 d |
| Senior | 2,100 | 7 | 1.45 | 10 d | 14 d | 21 d |
| Junior Partner | 6,600 | 8 | 1.65 | 24 d | 33 d | 50 d |
| **Total** | **15,000** | | | **3.0 mo** | **4.0 mo** | **6.1 mo** |

This is the whole reason for the slot cap and the billing-rate column. The
design doc's 15,000-billable target does not land in a 3–6 month window without
both.

### 9.3 Stat decay

| Stat | Rate | Empty from full | Per refill | Refills/day |
|---|---|---|---|---|
| Food | 4.0 %/hr | 25 hr | +40 → 10 hr runway | ~2.4 |
| Sleep | 3.0 %/hr | 33 hr | +37.5 avg → 12.5 hr | ~1.9 |

Total ≈ **4.3 mandatory interactions per day**, plus assignment finalizing and
event responses. That's the check-in cadence a tamagotchi needs. Compare to
current: 0.9 %/hr hunger = one takeout every 44 hours.

### 9.4 Family bar

Base 0.035 %/hr with the §5.5 stage multipliers:

| Segment | Multiplier | Duration | Cumulative |
|---|---|---|---|
| 100 → 75 | ×1.0 | 29.8 d | 29.8 d |
| 75 → 50 | ×1.5 | 19.8 d | 49.6 d |
| 50 → 25 | ×2.0 | 14.9 d | 64.5 d |
| 25 → 0 | ×2.0 | 14.9 d | 79.4 d |

Satisfies the doc's constraint that the bar cannot reach 75% inside one real
month (29.8 d ✓).

### 9.5 Productivity envelope

| Play quality | Food | Sleep | Stress | Product |
|---|---|---|---|---|
| Attentive | 100 | 100 | 20 | **1.00** |
| Decent | 80 | 60 | 40 | **0.86** |
| Sloppy | 40 | 40 | 60 | **0.39** |
| Spiral | 20 | 20 | 90 | **0.03** |

The spiral case is deliberately near-total. Recovery is possible but requires
deliberate action — which is the point of a care sim.

### 9.6 Re-running the model

```python
BANDS = [("1st",0,2100),("2nd",2100,4200),("3rd",4200,6300),
         ("Sr",6300,8400),("JrP",8400,15000)]
SLOTS = [4,5,6,7,8]
RATE  = [1.00,1.15,1.30,1.45,1.65]

def months(prod, util):
    return sum((hi-lo)/(s*prod*r*util)/24
               for (n,lo,hi),s,r in zip(BANDS,SLOTS,RATE)) / 30.44

for p,u,lab in [(0.90,0.95,"expert"),(0.75,0.85,"decent"),(0.60,0.70,"sloppy")]:
    print(f"{lab}: {months(p,u):.1f} months")
```

Target: expert ≥ 3.0, sloppy ≤ 6.5.

---

## 10. Open decisions

These need your call. Phase 1 implements the doc as literally written; flag
them before Phase 2.

### 10.1 The divorce death spiral

As specified: Family hits 25 → divorce → bar can't refill above 25 → ~15 days
later it hits 0 → **50/50 coin flip ends the run entirely**.

A player 4 months into a 4-month run has a 50% chance of losing everything to a
mechanic they can no longer act on. That's not tension, it's a punishment for
having played a long time, and it will produce a lot of rage-quits.

Three alternatives:

1. **Keep as written.** Maximally bleak, thematically consistent, brutal.
2. **Make the coin flip winnable.** Recovery actions (therapist consumable,
   AA subplot) let the player stack the odds — 50/50 becomes 20/80 if they've
   engaged with it. Preserves the threat, restores agency.
3. **Replace Game Over with a permanent debuff.** Alcoholism becomes a
   persistent stress and productivity penalty, plus a distinct darker ending at
   Partner. The run continues; the ending changes.

**My recommendation: option 2.** It keeps the dread of the doc's version while
making the outcome something the player earned.

### 10.2 The first-year plateau

First-year is 26–52 days — the longest single rank, at the point where the
player is least invested and has the fewest unlocked systems. This is the
churn cliff.

Mitigations to schedule into that window: the NPC arcs advance bi-weekly
(delivery guy, janitor, and the Vanessa/Halloway build), the first shop upgrades
should be affordable inside week one, and the second minigame should unlock at
second-year to give a visible reward for surviving.

Consider front-loading achievement unlocks across the first two weeks.

### 10.3 Concurrent assignment UX

Eight simultaneous assignments at Junior Partner is a lot of list to read. The
queue needs sorting, deadline-proximity color coding, and a "next up" summary,
or the endgame becomes spreadsheet management.

### 10.4 Ad placement

§8.1 proposes banner + one interstitial. Confirm you're comfortable with an
interstitial at all — a pure banner is less lucrative but zero-friction, and for
a game whose whole problem is retention, friction is expensive.

---

## 11. Graphics — practical advice

You asked whether this can be solved by coding. Partly, but the real blocker is
the *pipeline*, not the rendering.

**The actual problem.** Everything on screen is drawn with imperative canvas
calls — `drawScene()` is ~230 lines of `ctx.fillRect` building a lawyer out of
rectangles, with separate hand-written male and female sprite branches, and the
cutscene system duplicates the whole approach again in `drawCutsceneSprite`,
`drawCutsceneChild`, `drawCutsceneHouse`, and friends.
Every visual change is a code change. No artist can contribute, and you can't
iterate quickly.

**Fix the pipeline first.**

1. **Move to sprite sheets.** Draw or commission PNG sheets, load them once,
   and render with `ctx.drawImage`. Now art is data. A single `sprites.json`
   maps state (`male/idle`, `nonbinary/stressed`, `female/napping`) to frames.
   This is a few hours of work and unblocks everything else.
2. **Keep pixel art, and commit to it.** It's the right style: cheap to produce,
   ages well, matches the tamagotchi genre, and is forgiving of amateur
   execution in a way that smooth vector art is not. Lock a palette — 16 to 32
   colors — and a resolution (e.g. 64×64 for the associate) and never deviate.
3. **Turn off smoothing.** `ctx.imageSmoothingEnabled = false` and integer
   scaling, or your pixel art will look like mud.
4. **Animation is worth more than fidelity.** A 4-frame idle loop, a blink, a
   slump when stress is high, a head-on-desk when sleep is low. Cheap, and it
   makes the character feel alive far more than better static art would.
5. **Sourcing.** For a $0-budget start, itch.io has large free/cheap CC0 pixel
   asset packs — office tilesets and character bases exist. For a coherent
   custom look, a pixel artist on commission runs roughly $15–40 per character
   with a small animation set. Given that the game is one room and one
   character, the total art surface here is genuinely small — this is one of the
   cheapest games to art-up you could have picked.
6. **Aseprite** (~$20) is the standard tool and exports sprite sheets plus JSON
   frame data directly. If you want to do it yourself, that's the path.

**Order of operations:** sprite pipeline → office background and props → the
associate with animation states → minigame art. Do the pipeline before Phase 3,
because the six new minigames will otherwise each grow their own hand-rolled
drawing code and you'll be doing this twice.

---

## 12. Summary of changes by file

| Area | Action |
|---|---|
| `main.js`, `wrangler.toml` | Delete |
| `store-api.js` | Delete remote layer; catalog → `content/shop.js` |
| `renderer.js` | Split per §3.1 |
| Bitcoin, Breakaway, API settings | Remove entirely |
| `productivityMultiplier()` | Rewrite — threshold tiers, no floor clamp |
| `RANKS` | Replace — new thresholds, slots, billing rates |
| `state.stats.caffeine` | Remove; coffee folds into Sleep |
| `state.relationship` | Rename → `state.family`; new stage table |
| `checkSpecialization` / `#spec-overlay` | Remove; practice area moves to char creation |
| `pn(male, female)` | Rewrite for three genders; audit all call sites |
| `tick()` catch-up cap | 6 hr → 24 hr, plus "While you were out" summary |
| Store panel | → modal + hotbar |
| Right column | → tabbed panel |
| `startContractCrawler`, `startRedactionRush` | Retire |
| `startPaperBlitz` | Adapt → Offensive Objection |
| Minigames | 6 new, practice-gated, Finalize-gated, difficulty-scaled |
| Save system | IndexedDB + versioned migrations + export/import |
| NPCs, arcs, holidays, events, achievements, perks, PIP, juniors, rival | **Preserve.** Move, don't rewrite. |

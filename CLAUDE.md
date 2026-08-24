# CLAUDE.md — Loiter Lawyer

Read this file, then `SPEC.md`. Do not start work until you've read both.

---

## 1. What this is

A real-time Tamagotchi-style sim where you keep a BigLaw associate alive long
enough to make Partner. Currently a working Electron prototype. We are
converting it to an ad-supported web game and rebalancing it around a 3–6 real
month playthrough.

`SPEC.md` is the authoritative plan. This file is how to work on it.

---

## 2. Ground truth

- **The real source files in this directory are what you edit.** `renderer.js`,
  `index.html`, `style.css`, `store-api.js`, etc.
- `../loiterlawyertamagotchicodebase.md` is a **read-only concatenated dump**
  used to generate this directory. Never edit it. Don't cite line numbers from
  it — they don't match the real files.
- `../Loiter Lawyer Brainstorming.docx` is the owner's original design notes.
  `SPEC.md` already incorporates it. Consult only if SPEC.md seems to contradict
  itself.

---

## 3. The one rule that matters most

**Preserve the writing.**

Roughly 2,000 of the 5,092 lines in `renderer.js` are hand-written dialogue,
flavor text, log lines, NPC personalities, holiday jokes, and assignment titles.
This is the reason people like the game. It is the hardest part to replace and
the easiest thing to lose in a refactor.

When moving code between files:

- Move strings **verbatim**. Do not reword, shorten, "improve," de-duplicate,
  or fix perceived typos in flavor text.
- Do not collapse similar-looking entries into a template or a loop.
- Do not drop entries to keep a file short. If a file gets long, that's fine.
- If a string genuinely must change (e.g. it mentions Bitcoin, which is being
  removed), flag it in your summary rather than silently rewriting it.

**Verification.** These counts are the pre-refactor baseline for `renderer.js`.
After any move-only refactor, the totals across all new files must match:

| Marker | Count |
|---|---|
| `log(` calls | 149 |
| `msg:` entries | 88 |
| `desc:` entries | 79 |
| `flavorAssign/Done/Miss:` | 27 |
| `label:` entries | 124 |
| `name:` entries | 98 |
| Double-quoted strings ≥12 chars | 877 |
| Top-level `function` declarations | 114 |

Run the check yourself and report the numbers. Deviations that aren't explained
by an intentional deletion in SPEC.md are bugs.

---

## 4. How to work

**Do one phase at a time. Stop at the end of each phase and wait.**

SPEC.md defines Phases 0–4. Phase 0 is a pure refactor with no gameplay change;
Phase 1 is the rebalance and the first thing the owner will actually play.

Do **not** run ahead. Do not "start on Phase 1 while I'm here." The owner needs
to play each milestone before the next one is designed against it. If you finish
a phase early, stop and summarize.

When you finish a phase, report:

1. What changed, by file.
2. The content-preservation counts from §3.
3. Anything in SPEC.md that turned out to be wrong or impossible.
4. What you did *not* do, and why.

---

## 5. Verification, because there are no tests

This codebase has zero tests and 43 `Math.random()` call sites, so nothing is
reproducible. Before the Phase 0 refactor, build a safety net. This is part of
Phase 0, not optional.

1. **Seed the RNG.** Replace every `Math.random()` with a call to a seedable PRNG
   (mulberry32 is fine, ~5 lines). Export `setSeed(n)`. Default to a
   time-based seed in normal play.
2. **Golden-master harness.** A script that: sets a fixed seed, builds a default
   state, runs `tick()` for N simulated hours in fixed increments, and dumps the
   resulting state to JSON.
3. **Capture the baseline before you refactor anything.** Then after the
   refactor, the same script with the same seed must produce a byte-identical
   dump. Phase 0 changes no behavior, so any diff is a regression.
4. For Phase 1 onward the dumps *will* differ. That's expected — but review the
   diff deliberately rather than assuming.

Also add a smoke check that the page loads with no console errors, since much of
this code only runs in a browser.

---

## 6. Decisions already made

SPEC.md §10 lists open questions. They are resolved as follows. Implement these;
don't re-open them.

| § | Question | Decision |
|---|---|---|
| 10.1 | Divorce death spiral | **Option 2** — make the 50/50 coin flip winnable. Therapist sessions, the flowers/gifts consumables, and any family activity taken while below 25 each shift the odds. Floor the death chance at 20%, not 0%. The dread stays; the helplessness goes. |
| 10.2 | First-year plateau | Front-load unlocks. First shop upgrade affordable inside week one; at least 4 achievements reachable in the first two weeks; NPC arcs advance on the existing bi-weekly cadence. |
| 10.3 | Concurrent assignment UX | Sort the queue by deadline proximity. Color-code: red <6h, amber <24h, neutral beyond. Add a compact "next due" line above the queue. |
| 10.4 | Ad placement | **Banner only.** No interstitials anywhere, for now. Reserve the slot dimensions in CSS in Phase 2; wire an actual network in Phase 4. |

**Additional decision not in SPEC.md:** the summer associates
(`SUMMER_ASSOCIATES`, 10 archetypes) are currently gated to real-world June–July
via `isSummerSeason()`. Under a 3–6 month run most players will never see them.
Re-gate to **in-game career year** — each career year gets a "summer" window —
so every playthrough encounters one summer intern class. Same for any other
real-calendar gating that would fall outside a typical run. Holidays stay on the
real calendar; those are a deliberate surprise.

---

## 7. Traps in this codebase

Things that will bite you. All verified against the current source.

- **`state.relationship` is the Family bar.** Misleadingly named. SPEC.md
  renames it to `state.family` — do the rename and the migration together, and
  grep for every reader.
- **`load()` returns `null` on a parse error**, and the boot path treats `null`
  as a first boot, which triggers character creation and overwrites the save.
  A corrupted save currently destroys itself. Fix this in Phase 0 even though
  it's technically a behavior change — call it out in your summary.
- **`productivityMultiplier()` clamps to `[0.15, 1.25]`.** The floor must be
  removed for the new tier model; a starved associate must reach 0.
- **The three minigame boosts stack multiplicatively.** `litBoostUntil`,
  `corpBoostUntil`, and `regBoostUntil` are three separate `if` blocks each
  doing `mult *= 1.20`, so all three active gives ×1.73. This is a bug, not a
  feature. SPEC.md collapses them into one field.
- **`diamond_hands` achievement reads `state.bitcoin`.** Removing Bitcoin
  without removing this achievement leaves an impossible entry and corrupts the
  `(n/total)` counter.
- **`renderAll()` calls `renderBitcoin()`.** Easy to miss when deleting Bitcoin.
- **`const storeApi = window.storeApi;` at the top of `renderer.js`** depends on
  `store-api.js` being loaded first via a plain `<script>` tag. Converting to ES
  modules breaks this ordering. Convert the import properly, don't shim it.
- **`state.points` was renamed to `state.money`** and a migration line still
  handles old saves. Preserve it.
- **`RANKS` gates on billables AND reputation.** SPEC.md drops the rep gate;
  `rankIndex()` checks both.
- **`isSaturday()` and `isJewishHoliday()` are defined mid-file** inside the
  juniors section, not with the other date helpers. They're used by
  `JUNIOR_PROFILES[].available()`. Don't orphan them during the split.
- **Every billable-referencing constant is calibrated to a 3,600-billable
  endgame.** The new target is 15,000. SPEC.md §5.4 has the rescale table.

---

## 8. Conventions

- **No framework.** Vanilla JS. The game is canvas plus DOM bars; React earns
  nothing here.
- **Vite** for the build. Keep it near-zero-config.
- **ES modules** with explicit imports. No globals except where the browser
  requires it.
- `src/sim/**` and `src/content/**` must stay **pure** — no `document`, no
  `window`, no `localStorage`. All I/O lives in `src/ui/**` and
  `src/state/persistence.js`. This keeps a future native port cheap and makes
  the sim testable in Node.
- Keep the existing code style: 2-space indent, double quotes, semicolons.
- Don't add dependencies without asking. Current runtime dependency count is
  zero and that's worth protecting.

---

## 9. If the spec is wrong

SPEC.md was written against the code and its numbers are derived, but it isn't
infallible. If something in it is impossible, contradictory, or clearly worse
than an obvious alternative: **stop and say so** rather than silently doing
something else or implementing something you believe is broken.

The balance numbers in §9 of SPEC.md are load-bearing. Don't adjust them
casually — they're what makes a full run land in the 3–6 month window. If you
need to change one, re-run the model in SPEC.md §9.6 and report the new
projected run lengths.

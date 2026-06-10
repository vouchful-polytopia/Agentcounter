---
name: count-turn
description: Decompose an opponent's turn into actions from their score delta and the combined move count. The core score-counting procedure. Use every time the user reports a snapshot.
---

# count-turn

Input: a snapshot `(Δscore, Δmoves, hints?)` for one window. Output: the most likely action sequence, the updated star budget, and the game-file entry. Always read `rules.md` first — it holds the tables this skill references.

## 1. Strip automatic moves

Subtract the window's auto-moves from `Δmoves` to get the **player-action move count**. Auto-moves = (opponents who played in the window) + (1 if the window contains the last player of a game turn). The windows were worked out in setup-game and live in the game file. In a combined window (two opponents between your snapshots), the actions belong to *both* — split them.

## 2. Prune with hard constraints

Drop any action that's impossible this turn (rules.md § Hard constraints). The big ones: tech not yet researched → can't train that unit; star budget exceeded → can't afford it; no village captures or ruins before T2; monuments are task-gated and late; T0 fog only for Xin-xi/Oumaji.

## 3. Decompose Δscore into atoms

Use rules.md § Δscore quick lookup. Work from the **largest unambiguous atom down**: a tech (+100/200/300), a full village (+280), or a monument (+400) anchors the turn; then fit captures, upgrades, training, and fog/pop into what's left. Track a running remainder — `<delta, remaining>` — until it hits 0.

Two recurring ambiguities:

- **+5 multiples**: fog (+5/tile, free) vs. population (+5/pop, costs 2★/5★ to harvest). Split on the star budget — if stars are tight, fog explains more; a harvest must show a star spend.
- **upgrade turns**: a city event is +50 total (upgrade pt + accumulated pop) *unless* the reward is Explorer / Border / Pop-growth / Giant / Park, which add score on top. A workshop pick is +50 flat and +2 SPT (level-up +1, workshop +1); an Explorer pick is +50 plus +5/fog and only +1 SPT.

## 4. Check the move count and star budget

Every action costs moves (rules.md § Move cost table) — your decomposition's move total must equal the player-action count from step 1. And every star spend must fit `starting + accumulated SPT − spent`, using the **current** city count (tech prices rise as they capture). A decomposition that nails Δscore but breaks moves or stars is wrong.

## 5. Rank and present

Apply the soft heuristics (rules.md § Soft heuristics): trained units almost always move; cities captured last turn usually upgrade; early game favors tech and harvest; low fog-per-move at T2+ means a capture is coming. Present the top 2-3 surviving scenarios with confidence. Ask a clarifying question only when they're genuinely close.

## 6. Record

Write the confirmed (or best-estimate) sequence into `games/<name>.md` and mirror the deltas into the `.tsv`. Update the running star/SPT figures. Use the reporting format in rules.md § Reporting format. If the turn taught you a mechanic, log it in `betafeedback.md`.

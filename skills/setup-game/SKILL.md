---
name: setup-game
description: Bootstrap a new Polytopia score-counting game — collect format, map, roster and turn order, work out the snapshot windows, and create the game files. Use on first run when no active game exists, or when the user starts a new game.
---

# setup-game

Goal: stand up a new `games/<name>.md` and `games/<name>.tsv` with enough structure that turn counting can begin. Ask **one question at a time**; write each answer into the file before asking the next.

## Questions (in order)

1. **Game name** — short slug for the filenames (e.g. `winter-cup-r2`).
2. **Format** — 2v2 (ABBA) or 3v3 (ABBABA)? This fixes the turn order and the auto-move windows.
3. **Map type** — Pangea / Lakes / Dry / Continents / Archi / Water-world. Needed only to look up the league tribe-point cap in `tribes.md`.
4. **Which slot is the user's team** — A or B? The user sees their own turns directly; opponents are inferred.
5. **Roster, in turn order** — for each slot (A1, B1, B2, A2, … per the format), get player handle + tribe if known. Tribes are often unknown at start; leave blank and resolve later with the identify-tribe skill.
6. **Corner spawns** — does any player start in a map corner? Corner spawn = starting score − 5 (one fewer fog tile). Affects identification.

## Then compute and record

- **Turn order string**: 2v2 = `A1 B1 B2 A2`; 3v3 = `A1 B1 B2 A2 B3 A3`.
- **Snapshot windows** — the gaps between the user's own turns, and which opponents + auto-moves fall in each. Derive from the user's slot. Worked 3v3 example for a team-A user (`A1 B1 B2 A2 B3 A3`):
  - A1-end → A2-start: B1 + B2 played → 2 auto-moves (combined window; only ambiguous one).
  - A2-end → A3-start: B3 alone → 1 auto-move (clean attribution).
  - A3-end → next A1-start: no opponents, but end-of-game-turn fires → 1 auto-move (sanity-check window).
  - See rules.md § Turn orders for the auto-move rule (one per player end + one global end-of-turn on the last player).
- **League cap check**: sum your team's tribe points (tribes.md, by map). Opponents' total must also be ≤ cap — a pruning signal on their possible tribes.

## Create the files

`games/<name>.md` skeleton:

```
# <Game Name>

<format> <pattern>. Team <A|B> = us.

## League tribe-point cap (<map> <format>): <cap>
Our team: <tribe>(<pts>) + ... = <total>.

## Roster (turn order)
| Slot | Player | Tribe | Notes |
|------|--------|-------|-------|

## Windows
<the windows you computed>

## Turn log
### T0
...
```

Mirror the roster and per-turn deltas into `games/<name>.tsv` (tab-delimited) so the user can paste it into Google Sheets. Keep the two in sync after every turn.

When the skeleton is written, hand off to **count-turn** for the first snapshot.

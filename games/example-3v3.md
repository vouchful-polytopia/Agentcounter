# Example 3v3

Illustrative game showing the file format. All names are slot labels; no real players. Delete this when you start a real game (your real games are gitignored).

3v3 ABBABA. Team A = us.

## League tribe-point cap (Pangea 3v3): 7

Our team: Zebasi(4) + Yadakk(2) + Cymanti(1) = **7** (at cap). Opponents must also total ≤ 7 — a pruning signal on their tribes.

## Roster (turn order)

| Slot | Player | Tribe | Notes |
|------|--------|-------|-------|
| A1 | (us) | Zebasi | corner (start 610) |
| B1 | opp-1 | Yadakk | start 615; T0 road+move+train fingerprint |
| B2 | opp-2 | Imperius | start 515; T0 workshop opener |
| A2 | (us) | Yadakk | corner (start 610) |
| B3 | opp-3 | Bardur | start 515 |
| A3 | (us) | Cymanti | start 630 |

## Windows (snapshots at start + end of each of our turns)

Order: `A1 B1 B2 A2 B3 A3 | A1 …`

- **A1-end → A2-start**: B1 + B2 played (combined — the only ambiguous window). Auto-moves = 2.
- **A2-end → A3-start**: B3 alone (clean attribution). Auto-moves = 1.
- **A3-end → next A1-start**: no opponents played, end-of-game-turn fires. Auto-moves = 1.

## Turn log

### T0

- **B1 (Yadakk)**: 615 → 650 (+35), 3 actions. Place road → move warrior (5 fog, +25) → train warrior (+10). Road lets the warrior exit the capital 5×5 and reveal fog — confirms Yadakk.
- **B2 (Imperius)**: 515 → 565 (+50), 4 actions. Workshop opener: fruit ×2 (Organization start tech) → Lvl 2 → Workshop reward (+40) + accumulated pop (+10) → move warrior.
- **B3 (Bardur)**: 515 → 565 (+50), 4 actions. Same shape via animal ×2 (Hunting start tech).

### T1

- **B1 (Yadakk)**: 650 → 675 (+25), 2 actions. Move wa1 (3 fog) + move wa2 (2 fog) = 5 fog.
- **B2 (Imperius)**: 565 → 590 (+25), 2 actions. Move wa1 (3 fog, +15) + train wa2 (+10).
- **B3 (Bardur)**: 565 → 590 (+25), 2 actions. Move wa1 (3 fog, +15) + train wa2 (+10).

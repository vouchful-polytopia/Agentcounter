# Beta feedback log

Append-only changelog of rules learnings, to send upstream (PR or hand back to the maintainer). One dated bullet per learning.

**No player handles or game names.** Cite evidence by tribe + turn (e.g. "Cymanti T4: ...") so this file is shareable as-is. See `CONTRIBUTING.md`.

Format:

```
- YYYY-MM-DD [rules-fix | verify-resolved | new-mechanic | heuristic-miss | convention]: what was observed, the math that proves it, and what file/section changed.
```

<!-- entries below -->

- 2026-06-10 [rules-fix]: All 10 league tribe-point tables in tribes.md were stale (old layout topped out at 3-5 pts; new ones go to 7). Refreshed § League tables from current league lists. Notable shifts for pruning: Imperius/Quetzali now 5 on Dry/Lakes/Pangea 2v2; Aquarion/Polaris reach 6-7 on water maps; Polaris banned in Continents 3v3 and Archi 3v3 (absent from lists). Caps are per-game and not encoded in the tables — confirm the cap with the user at setup (this game: Dry 2v2, cap 6).
- 2026-06-10 [new-mechanic]: **Unit training cap = city level + 1** (Lvl1→2 units, Lvl2→3, …; user-specified). A city can't train past its cap. Added to rules.md § Hard constraints. Pruning impact: a Lvl-1-capital tribe already holding 2 units (start unit + one early train) is training-locked pre-upgrade/capture, so later +score must be movement/fog/harvest. Caught a misdecomposition: a Hoodrick T1 +25 (start Archer + a T0-trained warrior = 2 units, at cap) was wrongly read as two trains — the cap makes that illegal, so +25 = archer walking the vision corner (5 fog). Same cap forces Yadakk T2 +30 to be two warrior moves (6 fog), not a train. Per-city vs empire-pooled cap unverified.

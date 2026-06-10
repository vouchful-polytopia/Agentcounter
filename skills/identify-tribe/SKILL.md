---
name: identify-tribe
description: Identify an opponent's tribe in the early game from their starting score, T0 action fingerprint, and the league tribe-point cap. Use when a roster slot's tribe is still unknown (typically T0-T4).
---

# identify-tribe

Narrow an unknown tribe from three independent signals. Use all three — each prunes the others.

## 1. Starting score

Look up the score in `tribes.md`. Scores are derivable, not arbitrary:

```
start = 280 (Lvl 1 capital + 9 claimed tiles) + 125 (5×5 fog) + 5 × unit-cost-in-stars + 100 × tech-tier
```

Corner spawn = base − 5 (one fewer fog tile). A score often maps to several tribes (e.g. 515 = Xin-xi / Imperius / Bardur / Kickoo / Elyrion) — that's what the next two signals are for.

## 2. T0 action fingerprint

What was *possible* on T0 separates tribes that share a score. Key tells (see rules.md § Hard constraints for the full list):

- **+50 in 3-4 actions** = a workshop opener (harvest ×N → Lvl 2 → Workshop reward). Only Imperius (fruit), Bardur (animal), Kickoo (fish), Zebasi (crop) can afford it on T0. A +50 from a 515 tribe is also possibly Elyrion's enchant-mimic.
- **+5 in 2-3 actions, starts with a Shaman** = Cymanti (fungi harvest, delayed pop).
- **+35 via road + move + train** = Yadakk (Roads start lets the warrior exit the 5×5 vision and reveal fog).
- **fog revealed on T0 at all** = only Xin-xi (climb) or Oumaji (rider) can; everyone else's warrior is stuck in the capital's 5×5.
- **starts with a non-warrior unit** = Oumaji (Rider), Hoodrick (Archer), Quetzali (Defender), Vengir (Swordsman), Ai-Mo (Mind Bender), Polaris (Mooni), Cymanti (Shaman). Confirms via the score offset too.

## 3. League tribe-point cap

The opposing team's tribes must sum to ≤ the map cap (tribes.md, by map + format). Once you've pinned one or two of their tribes, the cap constrains the rest. If a candidate tribe would push their total over cap, drop it.

## Resolve

Cross the three signals. Record the confirmed tribe in the game file's roster and note what confirmed it (e.g. "T0 road fingerprint → Yadakk"). A physical sighting later (units seen on the map, usually T5+) is the final confirmation — update if it contradicts the inference.

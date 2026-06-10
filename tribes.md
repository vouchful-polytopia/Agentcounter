# Tribe Reference Data

Early-game reference for tribe identification and draft-cap pruning. Once all tribes are confirmed, this file can be skipped.

---

## Starting scores

Derivable, not arbitrary:

```
start = 100 (Lvl 1 capital) + 180 (9 claimed tiles) + 125 (5×5 fog revealed)
      + 5 × starting-unit star cost + 100 × starting-tech tier
      = 515 for a standard warrior/tier-1 tribe
```

Every entry below checks out against this formula (e.g. Vengir 730 = 515 + 200 extra for tier-3 Smithery + 15 for Swordsman-vs-warrior). Use it to sanity-check corner spawns and any future tribe reworks.

| Score | Tribes | Why |
|------:|--------|-----|
| 415 | Aquarion | no tech |
| 515 | Xin-xi, Imperius, Bardur, Kickoo, Elyrion | baseline |
| 520 | Oumaji | Rider (3★) start unit |
| 530 | Polaris | Mooni (5★) start unit |
| 615 | Zebasi, Yadakk, **Luxidoor ?** | tier-2 tech; Luxidoor = no tech + Lvl 3 capital (see things-to-verify) |
| 620 | Hoodrick, Quetzali | tier-2 tech + 3★ start unit |
| 630 | Cymanti | tier-2 tech + Shaman (5★) |
| 730 | Vengir, Ai-Mo | tier-3 tech + 5★ start unit |

**Corner spawn**: starting score is `base − 5` (1 fewer fog tile revealed; e.g. corner Imperius = 510).

Tribes sharing a starting score typically disambiguate during T0 from what actions were possible (e.g. a +50 with 3 moves on T0 implies a workshop opener, which narrows the candidates).

## Starting stars

| Starting stars | SPT | Tribes |
|---------------:|----:|--------|
| 2 | 4 | Luxidoor *(unique: low stars, high SPT — Lvl 3 starting city perk)* |
| 5 | 2 | Imperius, Bardur, Polaris, Zebasi, Cymanti, Ai-Mo, Vengir, Elyrion, Kickoo, Aquarion |
| 6 | 2 | Oumaji |
| 7 | 2 | Xin-xi, Yadakk, Hoodrick, Quetzali |

(SPT grows as cities are captured/upgraded — this table is only the *starting* SPT.)

Star budget is a hard ceiling on what an opponent can spend each turn: `starting_stars + Σ SPT − spent`. Use this to reject scenarios whose star cost exceeds the ceiling.

## Starting tech & units

Tier in parens — sets both the +100/200/300 score component and what they can buy next (a tier-2 starter does NOT own the tier-1 parent).

| Tribe | Start tech | Start unit | Notes |
|-------|------------|------------|-------|
| Xin-xi | Climbing (t1) | Warrior | Can reveal T0 fog (mountain vision) |
| Imperius | Organization (t1) | Warrior | |
| Bardur | Hunting (t1) | Warrior | |
| Oumaji | Riding (t1) | **Rider** | Can reveal T0 fog via rider movement |
| Kickoo | Fishing (t1) | Warrior | |
| Hoodrick | Archery (t2) | **Archer** | No tier-1 tech — can't harvest T0 |
| Luxidoor | *(none)* | Warrior | Starts with Lvl 3 city |
| Zebasi | Farming (t2) | Warrior | |
| Yadakk | Roads (t2) | Warrior | |
| Ai-Mo | Philosophy (t3) | **Mind Bender** | |
| Quetzali | Shields (t2) | **Defender** | |
| Vengir | Smithery (t3) | **Swordsman** | |
| Aquarion | *(none)* | Warrior | Water start |
| Elyrion | Hunting (t1) | Warrior | Enchants animals → polytaurs instead of harvesting for pop |
| Polaris | Frostwork (t1) | **Mooni** | |
| Cymanti | Hexology (t2) | **Shaman** | Fungi-harvest tech. Tier 2 confirmed by 630 start (515 + 100 + 15) and observed T0 fungi harvest with no tech buy |

---

## League tribe-point tables

Used for team draft caps. Each team's tribe-point total must be ≤ the map's cap. Refreshed 2026-06-10 from current user-supplied league lists (supersedes the prior layout). Polaris is **banned** in Continents 3v3 and Archi 3v3 (absent from those lists); allowed elsewhere.

### 2v2

**Dry 2v2**
| Pts | Tribes |
|----:|--------|
| 5 | Imperius, Quetzali |
| 4 | Zebasi, Oumaji, Yadakk, Luxidoor |
| 3 | Cymanti, Hoodrick, Bardur, Ai-Mo |
| 2 | Elyrion, Xin-xi |
| 1 | Kickoo |
| 0 | Vengir, Polaris, Aquarion |

**Lakes 2v2**
| Pts | Tribes |
|----:|--------|
| 5 | Imperius, Quetzali |
| 4 | Cymanti, Zebasi, Luxidoor, Ai-Mo |
| 3 | Yadakk, Hoodrick, Kickoo |
| 2 | Elyrion, Bardur, Xin-xi, Oumaji |
| 1 | Vengir, Polaris, Aquarion |

**Pangea 2v2**
| Pts | Tribes |
|----:|--------|
| 5 | Imperius, Quetzali |
| 4 | Zebasi, Oumaji, Yadakk |
| 3 | Hoodrick, Bardur, Ai-Mo, Luxidoor |
| 2 | Elyrion, Xin-xi, Cymanti, Kickoo |
| 1 | Vengir, Polaris, Aquarion |

**Continents 2v2**
| Pts | Tribes |
|----:|--------|
| 6 | Aquarion |
| 5 | Polaris, Kickoo |
| 4 | Zebasi, Imperius, Quetzali, Ai-Mo, Luxidoor, Cymanti |
| 3 | Yadakk, Hoodrick |
| 2 | Oumaji, Bardur, Elyrion, Xin-xi |
| 1 | Vengir |

**Archi 2v2**
| Pts | Tribes |
|----:|--------|
| 7 | Polaris |
| 5 | Aquarion |
| 4 | Luxidoor, Kickoo |
| 3 | Imperius, Quetzali |
| 2 | Ai-Mo, Cymanti, Bardur, Zebasi |
| 1 | Yadakk, Hoodrick, Xin-xi, Oumaji |
| 0 | Vengir, Elyrion |

### 3v3

**Dry 3v3**
| Pts | Tribes |
|----:|--------|
| 5 | Zebasi, Luxidoor, Oumaji |
| 4 | Imperius, Ai-Mo, Yadakk |
| 3 | Cymanti, Elyrion, Hoodrick, Bardur, Xin-xi, Quetzali |
| 2 | Vengir, Kickoo |
| 1 | Polaris, Aquarion |

**Lakes 3v3**
| Pts | Tribes |
|----:|--------|
| 5 | Luxidoor |
| 4 | Ai-Mo, Zebasi, Cymanti, Imperius, Hoodrick, Elyrion |
| 3 | Kickoo, Quetzali |
| 2 | Bardur, Yadakk, Xin-xi, Oumaji |
| 1 | Vengir, Polaris, Aquarion |

**Pangea 3v3**
| Pts | Tribes |
|----:|--------|
| 5 | Zebasi, Luxidoor, Oumaji |
| 4 | Imperius, Ai-Mo, Yadakk |
| 3 | Cymanti, Hoodrick, Bardur, Xin-xi, Quetzali, Kickoo, Elyrion |
| 2 | Vengir |
| 1 | Polaris, Aquarion |

**Continents 3v3** *(Polaris banned)*
| Pts | Tribes |
|----:|--------|
| 6 | Aquarion |
| 4 | Luxidoor, Kickoo, Ai-Mo, Cymanti, Zebasi, Imperius |
| 3 | Hoodrick, Quetzali, Yadakk, Oumaji |
| 2 | Elyrion, Xin-xi, Bardur |
| 1 | Vengir |

**Archi 3v3** *(Polaris banned)*
| Pts | Tribes |
|----:|--------|
| 7 | Aquarion |
| 5 | Luxidoor, Kickoo |
| 4 | Imperius |
| 3 | Ai-Mo, Cymanti, Bardur, Zebasi, Quetzali |
| 2 | Yadakk, Hoodrick, Xin-xi, Oumaji, Elyrion |
| 1 | Vengir |

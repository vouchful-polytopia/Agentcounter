# Polytopia Score Counting — Rules & Reference

Canonical ground truth for score-counting games. Read at the start of any counting session.

Source: user's direct specification (authoritative) plus tribe/tech/unit data mined from prior reference code. Items marked **?** need user verification when relevant.

---

## Score counting premise

Track opponent score deltas turn by turn. Infer what they did from `(Δscore, Δmoves)` plus hard constraints and soft heuristics. Blind until T5, then physical sightings start filling in.

- **Score** is reported **per opponent** — each opponent's delta is known.
- **Moves** are reported **combined (game-wide)** — must be split across whichever opponents played in the window.
- Team game only: 2v2 uses **ABBA**, 3v3 uses **ABBABA**.
- Snapshots are taken at the start and end of user's own turns. Between those snapshots, some subset of opponents + automatic moves fire.

---

## Tribe data (starting scores, stars, tech, league points)

See **tribes.md** — separate file to avoid context bloat once tribes are identified.

---

## Scoring table

### Units (trained) — every star = 5 pt

| Star cost | Score | Examples |
|----------:|------:|----------|
| 2★ | 10 | Warrior, Dagger, Centipede segment |
| 3★ | 15 | Archer, Ice Archer, Psychi, Rider, Hexapod, Amphibian, Defender, Kiton, **Polytaur** (3★/15 — confirmed current; pre-2026 logs show the old 2★/10) |
| 5★ | 25 | Mind Bender, Shaman, Swordsman, Battle Sled, Mooni |
| 8★ | 40 | Cloak, Catapult, Exida, Knight, Tridention, Raychi |
| 10★ | 50 | Any super unit, Doomux |
| 15★ | 75 | Ice Fortress |

Score when a unit is **killed** = negative of its train score (opponent's score drops by that amount).
**Embarking** a unit into a naval vessel = **0 score change**.

### Cities and tiles

| Event | Score |
|-------|------:|
| Lvl 1 city gained | 100 |
| Claimed tile | 20 |
| Revealed fog tile | 5 |
| Population point | 5 |

**Village capture (full)** = 100 (city) + 9 × 20 (tiles) = **280 pt**. Can be less if some of the 9 tiles were already claimed by an adjacent border.

### City upgrades

The upgrade itself scores a fixed amount. The pop accumulated to reach the threshold scores 5 pt per pop. **Together they total 50 pt** per upgrade (for non-bonus rewards).

| Upgrade | Upgrade pt | Pop needed | Pop pt | Total |
|---------|-----------:|-----------:|-------:|------:|
| Lvl 2 (Workshop only) | 40 | 2 | 10 | 50 |
| Lvl 3 | 35 | 3 | 15 | 50 |
| Lvl 4 | 30 | 4 | 20 | 50 |
| Lvl 5 | 25 | 5 | 25 | 50 |
| Lvl 6 | 20 | 6 | 30 | 50 |
| Lvl 7 | 15 | 7 | 35 | 50 |
| Lvl N | max(50−5N, 0) | N | 5N | 50 |

Pop threshold increases by +1 per level. The **50 pt total rule holds at all levels**.

**Reward options by level** (pick 1 of 2 per upgrade):

| Lvl | Option A | Option B |
|-----|----------|----------|
| 2 | Workshop (+1 SPT, 0 pt) | Explorer (fog reveal, +5/tile) |
| 3 | +5 Stars (0 pt — confirmed) | Resources (0 pt — observed; spawns harvestables) — City Wall placement unconfirmed **?** |
| 4 | Border Growth (+20/new tile) | +3 Population (+15 pt) |
| 5+ | Park (**+250 pt ?**) | Super Unit (Giant, +50 pt) |

**Exclusions from the 50 pt rule — these rewards add score ON TOP:**
- **Explorer** → fog tiles revealed (+5 each). Typical **75–225 pt** early; **200–310 pt** observed at T3-T5 (bigger frontier). Theoretical 0–370. Highly variable — can mask other actions on the same turn.
- **Border growth** (Lvl 4) → new claimed tiles (+20 each). Max **320 pt** (16 tiles).
- **Pop growth** (Lvl 4) → +3 pop (+15 score)
- **Giant** (Lvl 5+) → a free 10★ unit (+50 score)
- **Park** (Lvl 5+) → +250 score flat **?** — the score-war pick in long games

So e.g. a Lvl 4 upgrade that picks Pop Growth = 30 (upgrade) + 20 (4 old pop) + 15 (3 new pop) = 65 pt.

### Tech and monuments

| Event | Score |
|-------|------:|
| Tier 1 tech | 100 |
| Tier 2 tech | 200 |
| Tier 3 tech | 300 |
| Place monument | 400 (+15 from 3 pop = **415 total**) |

**Monuments are task rewards**, not tech-gated. Each becomes buildable (1 move) once its task fires:

| Monument | Task trigger |
|----------|--------------|
| Eye of God | Meet all players — realistic mid-game in 3v3; watch for a clean +415 |
| Gate of Power | Kill 10 enemy units — fires during sustained war |
| Park of Fortune | Get a city to Lvl 5 |
| Tower of Wisdom | Research the entire tech tree — very late |
| Grand Bazar | Upgrade ~5 cities to Lvl ≥2 **?** |
| Emperor's Tomb | Hoard ~100 stars **?** |
| Altar of Peace | Meditation + peace condition **?** — likely unreachable in perma-war team games |

### Temples **?**

Build ~20★ (forest temple cheaper). **+100 pt on build**, then **+50 pt per level-up, automatic every ~3 turns**, max Lvl 5 (300 pt total). Level-ups cost **0 moves** — a passive score tick like fungi. Late-game counting confound: a player with 3 aging temples drifts +150 with zero actions. Verify values on first sighting.

### Ruin rewards (capture = 1 move, T2 earliest)

| Reward | Δscore | Tell |
|--------|-------:|------|
| 10 stars | 0 | unexplained spending spike afterward |
| Free tech | +100×tier | exact +100/200/300 with no star spend that turn |
| Super unit (Giant) | +50 | |
| Explorer | +5/tile | fog spike far from their known units |
| +3 pop to nearest city | +15 | can trigger an upgrade on top |
| Veteran Swordsman | +25 | observed ("vet sw ruin") — free 5★ unit |
| Naval unit (water ruin) **?** | varies | verify if encountered |

---

## Move cost table

### Automatic (not player-initiated)

| Event | Moves |
|-------|------:|
| Start of game (only on T0) | 1 |
| End of each player's turn | 1 |
| End of each full game turn | 1 (fires on the LAST player of the turn — their end snapshot gets +2: their own eot +1 and global-eot +1) |

### Harvest costs & pop yields

| Resource | Star cost | Pop yield | Required tech |
|----------|----------:|----------:|---------------|
| Fruit | 2★ | 1 | Organization |
| Animal | 2★ | 1 | Hunting |
| Fish | 2★ | 1 | Fishing |
| Crop | 5★ | 2 | Farming |
| Fungi | 5★ | 1/turn × 2 turns (delayed) | Hexology (Cymanti) |

### Player actions

| Action | Moves | Notes |
|--------|------:|-------|
| Buy tech | 1 | |
| Harvest resource | 1 | |
| Build a building (road/port/monument/temple/etc.) | 1 | |
| Chop forest (←Forestry) | 1 | +1★, 0 score |
| Train unit | 1 | |
| Move unit | 1 | same cost regardless of tiles moved |
| Push unit (from upgrade/enchant) | 0 | |
| Upgrade city | 0 | |
| Choose upgrade reward (Workshop/Explorer/Stars/Walls/Border/Pop Growth/Giant) | 1 | Giant + push = 1+0 |
| Find lighthouse via movement | 0 | |
| Lighthouse → city upgrade choice | 1 | |
| **Combat** | | |
| Attack | 1 | |
| Kill (from attack) | 0 | no extra move |
| Escape (after attack) | 1 | |
| Dash | 1 | separate from the attack move |
| Persist kills (chain) | 1 | per unit in chain |
| **Unit management** | | |
| Promote to Veteran | 1 | move only, no score change (unverified — revisit if encountered) |
| Disband unit | 1 | owner loses unit's score value |
| Heal unit manually | 1 | |
| Heal via Mind Bender | 1 | |
| Shaman boost | 1 | |
| **Capture** | | |
| Capture village | 1 | |
| Capture city | 1 | |
| Capture ruin | 1 | |

**Net: upgrading a city = 1 move** (0 for the upgrade + 1 for the reward choice).

**Combat combos and their total moves:**
- Attack = 1
- Attack + Kill = 1 (kill is free)
- Attack + Escape = 2
- Dash + Attack = 2
- Dash + Attack + Escape = 3
- Dash + Attack + Kill + Escape = 3
- Persist chain = 1 per unit killed in chain

---

## Turn orders

### 2v2 — ABBA
Pattern per full game turn: `A1 → B1 → B2 → A2`

### 3v3 — ABBABA
Pattern per full game turn: `A1 → B1 → B2 → A2 → B3 → A3`

**Window auto-moves** = (number of opponents who played between your snapshots) + (1 extra if the window contains the last player of a game turn, for the global-eot tick).

Example — team A in 2v2 ABBA:
- **Window from A1 end → A2 start**: B1 + B2 played, both fired end-of-player-turn. Auto-moves = 2. Game turn does **not** end here (A2 hasn't played yet).
- **Window from A2 end → next A1 start**: no opponents played, but end-of-game-turn fires. Auto-moves = 1.

Work out specific windows when a game starts — depends on which position (A1/A2/B1/B2/…) the user is in.

---

## Hard constraints (pruning)

Any scenario violating these should be dropped:

- **T0 fog**: Only Xin-xi and Oumaji can reveal fog on T0. All other tribes' starting warrior is stuck on the capital tile with nothing to explore.
- **T0 movement**: Only Oumaji (rider) and Xin-xi (can climb) have meaningful T0 moves. Others may still have 1 move if they bought Riding + trained a rider, but this is rare.
- **No village captures before T2**: units need ≥ 2 turns of walking to reach a village. T2 earliest, T3 typical.
- **No ruins before T2**: same reason.
- **Monuments**: gated by tasks, not tech (see § Tech and monuments). Earliest realistic: Eye of God (meet all players) or Gate of Power (10 kills) mid-game; the rest are late. Any +400/+415 before T8 is near-impossible.
- **8★ units**: need a T2/T3 tech chain. Earliest T3.
- **10★ units**: mostly from upgrades (Giant), direct train is late. T5+.
- **15★ units (Ice Fortress)**: very late, T8+.
- **T3 tech**: can't realistically happen before T3 (stars + tech chain).
- **T0 workshop whitelist**: only tribes that can reach 2 pop on T0 within their star budget can do the +50 workshop opener: **Imperius** (fruit ×2 = 4★), **Bardur** (animal ×2 = 4★), **Kickoo** (fish ×2 = 4★), **Zebasi** (1 crop = 5★, exactly affordable). Everyone else fails: no harvest tech and can't afford tech (5★) + 2 harvests (4★) = 9★ on a ≤7★ budget (Xin-xi, Oumaji, Yadakk, Hoodrick, Quetzali, Vengir, Ai-Mo, Polaris, Aquarion); Cymanti's fungi pop is delayed; Elyrion converts animals instead of harvesting. Luxidoor starts Lvl 3 — different fingerprints entirely. HOWEVER, Elyrion has an alternative +50 T0 path that mimics the workshop fingerprint: **enchant polytaur (+15) + push/move warrior to reveal 5 fog (+25) + train warrior (+10) = +50 in ~3-4 actions**. So a T0 +50 from a 515-start tribe could be workshop OR Elyrion-enchant. Do not hard-eliminate Elyrion from +50 fingerprints.
- **Elyrion enchant mechanic**: enchanting a neutral animal converts it to a polytaur (counts as training a 3★/15-score unit, 1 move). Unique to Elyrion via Hunting start tech. **Enchant and the resulting push/move are a SINGLE move, not two** — the push happens as part of enchant, not separately. So an Elyrion T0 +50 path is only 3 scored actions: enchant-push <40> + train wa <10> + filler <0>, NOT 4. Don't double-count. (Pre-2026 logs show enchant at the old 2★/10, making this path +45 — only relevant when reading old logs.)
- **Cymanti specifics**:
  - Starts with a **Shaman** (not a warrior) as its capital unit.
  - **Fungi harvest**: unique Cymanti harvest that gives **+1 pop per turn for 2 turns** (not a burst — a delayed yield). On the turn fungi is harvested, score only ticks +5; next turn, another +5 lands automatically without an action.
  - Explains the Cymanti T0 "+5 in 3 actions" pattern: shaman move + fungi harvest + filler.
- **Fruit harvest requires Organization tech**: fruit is NOT a free no-tech harvest. Tribes without Organization at start (e.g. Yadakk, Xin-xi, Bardur, Kickoo, Oumaji, Zebasi-no-wait-Zebasi-has-Farming…) cannot harvest fruit on T0. Only Imperius and Luxidoor start with Organization. This invalidates "workshop opener via fruit×2" for most tribes unless they buy Organization first. Note: Zebasi has Farming, not Organization — a Zebasi workshop opener runs through a crop harvest, not fruit.
- **Capital has 5×5 vision; warrior spawns in the center**. This means:
  - A plain **1-tile warrior move** on T0 stays inside the 5×5 → **reveals zero fog** (it's a legitimate 0-score action).
  - A **2-tile effective move** (e.g. road + move, or riding) exits the 5×5 and **reveals fog** (+5 per new tile).
  - So Yadakk's "road + move warrior" combo reveals fog *because of the road*, not because movement always reveals fog. Plain moves ≠ fog. Observed: a Yadakk T0 with road + move + train scored +35, while a Yadakk T0 with train + move (no road) scored only +10.
  - **Corner-map warriors reveal MORE fog per step**: a warrior near a map corner, walking into the fog side, can reveal **5 new tiles** in one step (L-shape frontier), not the usual 3. This means corner-start tribes can score +25 from a single well-placed warrior move on T1 (after a setup 1-tile move on T0 to pre-displace the warrior toward the corner).
- **Tech tree**: can't train a unit whose required tech isn't researched (e.g. rider ← Riding, archer ← Archery, knight ← Chivalry).
- **Star budget**: can't spend more stars than they have. Income = starting + accumulated SPT. Zero-score star events that loosen the ceiling: ruin (+10★ — confirmed), Lvl 3 "+5 Stars" reward (confirmed), chop forest (+1★ each; ←Forestry; 1 move, 0 score), meeting a new tribe (+3/+5/+7★ — hypothesis: `1 + 2 × met party's city count`, fits all observations so far, meaning **meet bonuses leak city counts**; teammates meeting each other also collect it), markets (late, ←Trade). Ai-Mo pays ~20% less for tech (Philosophy discount — confirmed). **City income = city level (+1 for capital)** — confirmed: each captured Lvl 1 city = +1 SPT immediately.
- **Population threshold**: can't upgrade to Lvl N without `needed[N]` pop accumulated in that city.
- **Upgrade to lvl N** requires current level ≥ N−1 (can only upgrade one level at a time per harvest-overflow cycle).
- **Unit training cap = city level + 1** (user-specified): a Lvl-1 city supports **2** units, Lvl-2 → 3, Lvl-N → N+1. A city cannot train a unit that would exceed its cap. **Strong early pruner**: a Lvl-1-capital tribe already holding 2 units (e.g. start unit + one early train) is *training-locked* until it upgrades or captures — so any further +score that turn is movement/fog/harvest, **not** a new unit. (Whether the cap is strictly per-city or pools across the empire is unverified **?**.)

---

## Soft heuristics (likelihood adjustments)

When multiple scenarios fit the math, these push ranking:

- **Unit trained last turn** → very likely moved this turn (exploring) — big boost on `move_unit` likelihood. **It is rare for a unit to not move at all** — when in doubt, assume every unit moved.
- **Track unit count across turns**: once a player has 2+ warriors, they'll typically move all of them each turn. Fog-reveal totals can come from multiple warriors' combined movement, not a single unit.
- **Low fog yield at T2+ (≤1-2 tiles per unit move) = units hugging an objective** (village, ruin, lake edge) — expect a capture within 1-2 turns. Observed: a 6-fog, 3-move T3 preceded a 13-move double-capture T4.
- **City captured last turn** → very likely upgraded (workshop) this turn — boost `upgrade_lvl2`.
- **Early game (T0-3)** → tech purchases very common.
- **Mid game (T3-8)** → village captures peak.
- **Full 9-tile captures** more common than partial captures.
- **Workshop** is the most common Lvl 2 reward. The +2 SPT after a workshop upgrade = **+1 from the level-up (income = city level) + 1 from the workshop** — confirmed (capture gives +1 alone; capture→Lvl2+workshop gives +2). So an **Explorer pick still yields +1 SPT** from the level-up. SPT income is collected at the start of the next turn, not EoT.
- **Harvesting** is very common T0-4.
- **Tier-2-start tribes (Hoodrick, Quetzali, Yadakk) buy a t1 harvest tech early** (T1-T3) to unlock pop growth — they start with no harvestable resource. Observed: Hoodrick bought Hunting/Org on T2, then Forestry T4. Expect a +100 fingerprint from them in the first few turns.
- **Monument** very unlikely before T10+.
- **Luxidoor T0**: already has Lvl 3 city → much more flexible opener than other tribes.
- **Fog reveal without movement** = explorer reward (only plausible if they just upgraded).

---

## Tech tree — tiers and costs

Tier sets the score (+100/200/300) and the price. Five branches, two tier-2 children each, one tier-3 child each:

| Tier 1 (100 pt) | Tier 2 (200 pt) | Tier 3 (300 pt) |
|-----------------|------------------|------------------|
| Climbing | Mining → | Smithery |
| | Meditation → | Philosophy |
| Fishing | Sailing → | Navigation |
| | Aquaculture **?** → | Aquatism |
| Hunting | Archery → | Spiritualism |
| | Forestry → | Mathematics |
| Organization | Farming → | Construction |
| | Shields (a.k.a. Strategy) → | Diplomacy |
| Riding | Roads → | Trade |
| | Free Spirit → | Chivalry |

(Naval branch names post-ocean-rework marked **?**. Special tribes rename/replace branches but tiers are preserved.)

**Tech cost formula** (CONFIRMED vs. second game's count: T1@1c=5★, T2@1c=6★ ×2, T2@2c=8★): `stars = 4 + tier × (cities owned at purchase)`.
- 1 city: T1 = 5★, T2 = 6★, T3 = 7★
- 2 cities: T1 = 6★, T2 = 8★, T3 = 10★
- 3 cities: T1 = 7★, T2 = 10★, T3 = 13★

Implications for pruning:
- Tech gets pricier as they capture villages — star-budget checks must use **current city count**, not starting.
- A tribe starting with a tier-2 tech does **NOT** own its tier-1 parent (confirmed by starting scores: Zebasi = +200 exactly). They can still buy the tier-3 child directly (e.g. Yadakk → Trade at 7★ on T0 — rare but legal).
- T0 tech-buy fingerprints: +100 in 1 move = any 5★+ tribe buying T1. +200 in 1 move = a 6★+ tribe buying T2 under a tier-1 start tech (e.g. Xin-xi → Mining at 6★).
- **Philosophy discount is real**: Ai-Mo paid 4★ for a T1 tech @ 1 city where Hoodrick paid 5★ in the same game. ~20% off; rounding at higher tiers unverified.

## Unit → tech inference table

Seeing a unit confirms the required tech was researched.

| Unit | Requires |
|------|----------|
| Rider | Riding |
| Archer | Archery (via Hunting → Archery) |
| Defender | Shields |
| Swordsman | Smithery |
| Mind Bender | Philosophy (via Climbing → Meditation → Philosophy) — consistent with Ai-Mo starting Philosophy + Mind Bender |
| Catapult | Mathematics (via Forestry → Mathematics) |
| Knight | Chivalry (via Riding → Free Spirit → Chivalry) |
| Cloak | Diplomacy (via Shields → Diplomacy) |
| Rammer | Sailing **?** |
| Bomber | Navigation **?** |
| Ice Archer | Frostwork |
| Amphibian | Aquatism **?** |
| Tridention | Aquatism → Spearing **?** |
| Battle Sled | Polar Warfare **?** |

Tribe-specific units (polytaur, hexapod, kiton, mooni, exida, raychi, dagger, centipede segment) come with the tribe's starting tech and don't require extra research.

Action → tech inference: **Disband** requires Free Spirit. **Bridges** require Roads. **Markets** require Trade (markets give stars, not score — late-game SPT confound).

---

## Δscore quick lookup (single-action fingerprints)

Decompose a turn's delta into these atoms. Multi-action turns are sums; start from the largest unambiguous atom (tech, village, monument) and work down.

| Δ | Candidates |
|--:|------------|
| 0 | move with no new fog, road/bridge, embark, heal, boost, freeze, disband*, promote vet, City Wall / Stars reward |
| +5 | 1 fog tile; +1 pop (fruit/animal/fish harvest, fungi tick) |
| +10 | train 2★ unit; 2 fog; crop harvest (+2 pop) |
| +15 | 3 fog (the typical single-warrior step); train 3★ unit; +3 Pop reward |
| +20 | 1 claimed tile; 4 fog |
| +25 | 5 fog (road-boosted or corner step); train 5★ unit |
| +40 | train 8★ unit; 8 fog; Lvl 2 upgrade event alone |
| +50 | Giant; any upgrade event + its pop (50-rule); 10 fog |
| +100 | tier-1 tech (bought or ruin); new Lvl 1 city |
| +200 | tier-2 tech |
| +250 | Park **?** |
| +280 | full 9-tile village capture |
| +300 | tier-3 tech |
| +400/415 | monument (bare / incl. its 3 pop) |
| −5k | unit worth 5k lost (killed or disbanded*) |

*Disband: 1 move, owner loses the unit's full score value, refunds half cost in stars.

The +5-multiple ambiguity (fog vs pop) splits on stars: pop costs stars (2★/5★ per harvest), fog is free. When the star ceiling is tight, fog explains more.

## Reporting format

Post scoring reports in this format (one block per player per turn):

```
<Tribe> t<turn>
Score: <old> -> <new> (+delta)
(<stars>:<spt>)    # before the turn
Move N: <action> <score-delta>
Move N+1: <action> <score-delta>
Move N+2: eot
(<stars>:<spt>)    # after the turn
```

- Score delta per action in angle brackets like `<15>` or `<25>`.
- For big multi-action turns, optionally use `<delta, remaining>` where `remaining` = turn delta still unattributed after this action (e.g. `forestry <200,345>` → `capture <280,65>` → `... <15,0>`). Decomposition is done when it hits 0.
- When two scenarios stay live, carry both star states forward (e.g. `(6,4)W or (3,4)F` for warrior-vs-fungi) until a later snapshot kills one.
- `eot` = end-of-turn auto-move.
- Stars/SPT snapshot both before and after.

## Glossary

- **T0/T1/…** — Turn 0, Turn 1, etc. T0 is the game-start snapshot before any full turn.
- **SPT** — Stars Per Turn (income).
- **Blind counting** — inferring actions without visual confirmation (pre-T5 usually).
- **Window** — the gap between two of the user's own snapshots; contains some opponents' turns + automatic moves.
- **Full capture** — capturing a village with all 9 tiles claimed (280 pt). Less tiles if border overlap.

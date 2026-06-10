# agentcounter

An agent that counts score for long-running competitive Polytopia games.

Polytopia team games (2v2, 3v3) run for months. The score screen shows each opponent's running total and a combined move count, but not *what they did*. agentcounter turns an agentic LLM (Claude Code, Codex, …) into a score counter: you feed it each snapshot `(Δscore, Δmoves)`, it infers the turn — the captures, tech, training, fog reveals — and keeps a turn-by-turn log you can share with your team.

## Why an agent, not a calculator

The arithmetic looks like a job for a script, but it isn't. The same `Δscore` decomposes many ways, and choosing among them needs judgement: which unit probably moved, whether a capture took all 9 tiles, what a fog spike means given where their units were last seen. A deterministic solver was tried and missed too many real turns. agentcounter keeps the brain at the wheel and uses code only as reference data, not as a decision-maker. It shows its decomposition every turn so you can check the math.

## Quick start

```bash
git clone https://github.com/<you>/agentcounter.git
cd agentcounter
claude        # or: codex
```

On first launch the agent reads `AGENTS.md`, sees no active game, and runs the **setup-game** skill — a short Q&A (format, map, roster, your slot) that creates your game files. Then you just report snapshots:

> B1 went 650 → 685, combined moves +5

and it walks the decomposition, ranks the likely scenarios, and logs the turn.

## What's in the box

| Path | Purpose |
|------|---------|
| `AGENTS.md` | the operating manual every agent reads first |
| `CLAUDE.md` | thin entry point for Claude Code (points to AGENTS.md) |
| `rules.md` | canonical scoring tables, move costs, hard constraints, heuristics |
| `tribes.md` | starting scores/stars/tech and league tribe-point caps |
| `things-to-verify.md` | open rules questions flagged `?` |
| `skills/` | the procedures the agent runs |
| `games/` | your per-game turn logs (gitignored — only the example ships) |
| `memory/` | cross-game notes — your working file & dated notes are gitignored; only `longterm_memory.example.md` ships |
| `betafeedback.md` | changelog of rules learnings to send upstream |

## Skills

| Skill | When it runs |
|-------|--------------|
| `setup-game` | first launch / new game — builds the game files and works out the snapshot windows |
| `identify-tribe` | early turns — pins an unknown opponent tribe from score + T0 fingerprint + league cap |
| `count-turn` | every snapshot — the core delta-decomposition procedure |

## Rules change with the game

Polytopia patches change unit costs, upgrade rewards, and tech prices. `rules.md` reflects a specific era and marks anything uncertain with `?`. When the game contradicts the file, trust the game — fix `rules.md`, and log it in `betafeedback.md` so the fix can come back upstream.

## Contributing

Better rules, new tribe data, and new skills are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). The one rule: **no player handles or game names** in anything you submit. Cite evidence by tribe and turn (e.g. "Cymanti T4").

## License

MIT — see [LICENSE](LICENSE).

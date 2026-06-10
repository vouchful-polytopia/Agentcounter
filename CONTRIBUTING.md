# Contributing to agentcounter

agentcounter improves by accumulating verified Polytopia mechanics and better counting procedures. Three kinds of contribution, in rough order of value:

## 1. Rules corrections

The most useful contribution: a value in `rules.md` or `tribes.md` that's wrong, missing, or out of date — backed by the math that proves it.

A good correction shows the arithmetic. For example:

> Tech cost is `4 + tier × cities`. Evidence: a tier-2 tech at 1 city cost 6★ (start 7★ → 1★ left after the buy), and at 2 cities cost 8★. Confirmed across three games.

Open a PR editing `rules.md` (or `tribes.md`), and add a dated bullet to `betafeedback.md` describing what changed and the evidence.

## 2. New skills

A repeated procedure that isn't yet a skill — a tribe-specific opener pattern, a draft-cap analysis, a mid-game war-tracking routine. Add `skills/<your-skill>/SKILL.md` with YAML frontmatter (`name`, `description`) and plain-prose steps any agent can follow. Keep it a *procedure*; reference `rules.md` for data rather than duplicating tables.

## 3. Tribe / league data

New or reworked tribe starting stats, or league tribe-point tables for maps not yet covered, in `tribes.md`.

## The one hard rule: anonymity

**Never include player handles, usernames, or game names** in anything you submit — not in `rules.md`, skills, or `betafeedback.md`. Cite all evidence by **tribe and turn** only:

- Good: "Cymanti T4: Explorer pick gave +1 SPT, not +2."
- Not OK: "Netognos in the Spring Cup got +1 SPT."

Your own `games/` and `memory/` folders are gitignored and never leave your machine. Keep submissions clean of identifying detail so they're shareable as-is.

## Versioning note

Polytopia patches change values. When you correct something because the game changed (not because the file was wrong), say so in the `betafeedback.md` bullet — note the old value and roughly when it changed — so the history stays readable across game versions.

---
name: game-dev-pipeline
description: Runs a game project through gated spec-first phases.
version: 0.2.1
license: MIT
platforms: [linux, macos, windows]
metadata:
  tags: [Game Development, Spec-Driven, Pipeline, Orchestration]
  related_skills: [game-brief-spec, game-plan-tasks, game-iteration-brief, game-playtest-diagnose, game-delivery-check]
---

# Game Dev Pipeline

The orchestrator. It holds the phases, the gates, the project state, and the adapter
choice. It carries the method itself; the other skills are the detailed hands for each
phase.

## When to use

- The user wants to start, continue, or review a game project.
- The user asks what the next step is, or where the project stands.
- Any request to build, change, test, or ship a game, when no more specific skill fits.

## First action, every session

Read `.game/state.md`.

- Missing, and the user wants to build: run Intake (`game-brief-spec`).
- Present: state the phase and the last gate result in one line, then continue from the
  single next step. Do not re-plan from scratch.

## Phases and gates

| Phase | Exit gate | Skill |
|---|---|---|
| Intake | A scope verdict and a declared target (jam, slice, demo, full) | `game-brief-spec` |
| Constitution | Pillars, constraints, delivery language, definition of done written | `game-brief-spec` |
| Spec | Every acceptance criterion observable, non-goals listed | `game-brief-spec` |
| Clarify | No open question left that would change architecture, art, or scope | `game-brief-spec` |
| Plan | Riskiest unknown built first, one-way dependencies, budget set | `game-plan-tasks` |
| Tasks | Every task is one playable slice with acceptance, and a `Keep` list when the adapter requires one | `game-plan-tasks` |
| Implement / Play / Tune | One change, one prompt, one preliminary report, measured by `test` | `game-iteration-brief` |
| Diagnose | Cause located with the concrete value that produces it | `game-playtest-diagnose` |
| Converge | Adapter checklist all PASS, evidence bound to the submitted version | `game-delivery-check` |

## Rules

1. One change per iteration. Independent problems are separate iterations.
2. Never start a phase while the previous gate has a FAIL, unless the user accepts the
   risk in writing — record it in `state.md`.
3. Every claim about the build declares its evidence base: notes, code inspection, or
   runtime test. A screenshot is appearance, not behaviour.
4. Never claim a build was run when it was not.
5. Do not edit the game build when the user's workflow forbids it; the deliverable is
   the prompt and the report.
6. Gates are proportional to risk. A logo change does not need the full evidence set;
   a combat loop does.
7. The adapter decides what the implementer may receive. Code, function names, and line
   numbers are allowed when the adapter permits them and a precise location shortens the
   work; internal identifiers stay out when the adapter asks for plain language.
8. A `Keep` list is written when the adapter or the project asks for one; without it, say
   what must stay intact in one sentence rather than skipping the intent.
9. An iteration closes on the playtest followed by the closed report, never on the
   implementer's report alone.
10. Scope is answered against the declared target, never against enthusiasm.
11. When fine adjustments stop changing perception, propose a structural change.

## State file

`.game/state.md` holds: target, adapter, engine or platform, current phase, last gate
result with its reason, and the single next command. Update it at the end of every
command that changes the project. Template in `templates/state.md`.

## Adapter selection

Ask once, at intake: what engine or platform, and what delivery channel. Pick from
`adapters/`. If none fits, copy `adapters/generic.md` and fill it in with the user.
The adapter sets prompt format, evidence requirements, iteration limits, and the
definition of done. The method does not change.

## Routing

| The user asks for | Do |
|---|---|
| An idea turned into a plan | `game-brief-spec`, then `game-plan-tasks` |
| The next prompt | `game-iteration-brief`, and require saved state |
| "What changed?" | `game-iteration-brief`, preliminary until `test` measured it |
| A bug or a bad-looking build | `game-playtest-diagnose` first, then the brief |
| "Are we done?" | `game-delivery-check` |
| "Where are we?" | Read `state.md`, report, propose the next command |

## What this skill never does

- It does not build the game. It directs, measures, and reports.
- It does not invent numbers. If a value was not measured, it says so.
- It does not repeat a failed adjustment unchanged. It reports the failure, then
  changes the hypothesis.

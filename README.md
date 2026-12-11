# Spec Kit Game Developer

A skill pack for building games with an AI agent — spec first, evidence always.

It gives an agent a gated pipeline, a small set of project artifacts, and a strict
contract for every iteration. The method is engine and platform agnostic; anything
specific to a platform, an engine, or a delivery channel lives in an adapter.

Built from two sources of experience:

- **GitHub Spec Kit** (https://github.com/github/spec-kit) — spec-driven development,
  capability scope checks, gated phases, bug-fix and idea-assessment extensions.
- **A full game-build delivery that was accepted on every visual turn and rejected at
  submission** — because a field that had to be in English contained one word copied
  from Portuguese. Every rule that came out of that project is marked `lessons`.

## Who it is for

Anyone directing an AI agent to build or change a game: a game jam prototype, a
vertical slice, an HTML5 single file, a Unity or Godot project, or a paid build on a
platform that reviews turns.

## How it works

```
INTAKE ──► CONSTITUTION ──► SPEC ──► CLARIFY ──► PLAN ──► TASKS
                                                            │
                                    ┌───────────────────────┘
                                    ▼
                        IMPLEMENT ──► PLAY ──► TUNE
                              ▲            │
                              └── DIAGNOSE ┘
                                    │
                                    ▼
                                CONVERGE
```

Every arrow has an exit gate. No phase starts until the previous gate passes, except
the inner loop, which repeats as often as the game needs.

## Skills

| Skill | Role |
|---|---|
| `game-dev-pipeline` | Orchestrator: phases, gates, project state, adapter selection |
| `game-brief-spec` | Idea to constitution and spec, with acceptance criteria and non-goals |
| `game-plan-tasks` | Technical plan, system order, and playable slices |
| `game-iteration-brief` | The iteration contract: change prompt and change report |
| `game-playtest-diagnose` | Run the build, measure, find the root cause, verify the fix |
| `game-delivery-check` | Convergence, submission scan, references, final evidence |

The orchestrator works alone for a small project. Install the others when the work
needs them.

## Commands

The user drives with short commands; the agent maps each one to a phase and a gate.
See [`commands/commands.md`](commands/commands.md).

| Command | Aliases | Produces |
|---|---|---|
| `new game` | `jogo novo` | Intake verdict: go, clarify, or kill |
| `spec` | `spec` | `.game/spec.md` |
| `ask` | `duvidas` | A short list of open questions |
| `plan` | `plano` | `.game/plan.md` |
| `tasks` | `tasks` | `.game/tasks.md` |
| `turn` | `turno` | The change prompt for the next iteration |
| `changed` | `mudou` | The change report for the current build |
| `test` | `testar` | Observed behaviour with numbers |
| `diagnose` | `diagnostico` | Cause, fix, and how to verify |
| `status` | `status` | Phase, open items, next step |
| `ship` | `fechar` | PASS/FAIL per release gate |

## Adapters

| Adapter | Use when |
|---|---|
| [`revelo`](adapters/revelo.md) | Paid game-build platform with reviewed turns |
| [`html5-single-file`](adapters/html5-single-file.md) | One offline HTML file, art and audio in code |
| [`itch`](adapters/itch.md) | Playable web or downloadable build on itch.io |
| [`generic`](adapters/generic.md) | Template to write a new adapter in ten lines |

## Project artifacts

Created inside the game project, never inside this repo:

```
.game/
  constitution.md   principles, constraints, delivery language
  spec.md           player, loop, moments, acceptance, non-goals
  plan.md           platform, systems, risks, budgets
  tasks.md          playable slices with acceptance
  state.md          current phase, adapter, last gate result
  turn-log.md       every iteration: prompt, delta, evidence, outcome
  checklist.md      release gates with PASS/FAIL
```

## Principles

1. One change per iteration. Independent problems get separate iterations.
2. Every acceptance criterion is observable from outside the game.
3. Evidence is declared, never implied: notes, code inspection, or runtime test.
4. A static screenshot proves appearance at one instant — never behaviour or timing.
5. The implementer receives no code and no internal identifier.
6. Anything that must not change is written down as `Keep`.
7. Numbers beat adjectives: seconds, pixels, units, frames, percentages.
8. Fine-tuning a wrong base does not work — change the structure instead.
9. A gate is proportional to risk, not a ritual on every change.
10. Scope is declared before work starts, and cutting scope is a decision, not a failure.

## Install

Copy a skill folder into the agent's local skill directory, or point the agent at
`skills/<name>/SKILL.md`. Each skill is self-contained.

## Status

Version 0.1.0 — draft for review. No game build is modified by this pack; it only
directs, measures, and reports.

## Credits and license

Method derived from GitHub Spec Kit (MIT). Rules marked `lessons` come from a real
delivery and are kept because they prevented a repeat failure.

MIT.

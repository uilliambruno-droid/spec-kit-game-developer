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
| `adapter` | `adapter <name>` | The platform configuration in use, and what it changes |

There is no `implement` command. This pack directs, measures, and reports; the build is
changed by the platform's own AI, another agent, or you.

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
5. A prompt carries only what the adapter allows: where the adapter withholds it, no
   code, no function names, no line numbers, no internal identifier reach the implementer.
6. What must not change is written down, when the adapter or the project asks for it —
   a short list that prevents the next iteration undoing this one.
7. Numbers beat adjectives where a number exists. Where it does not, a comparison a
   reviewer can repeat beats an invented threshold.
8. Fine-tuning a wrong base does not work — change the structure instead.
9. A gate is proportional to risk, not a ritual on every change.
10. Scope is declared before work starts, and cutting scope is a decision, not a failure.

## Install

Copy a skill folder into the agent's local skill directory, or point the agent at
`skills/<name>/SKILL.md`. Each skill is self-contained.

## Step by step: your first game

This is the whole path from an idea to a submitted build. Each step names the command,
what you type, what comes back, and the gate that must pass before the next step.

### Step 0 — Prepare the project and pick the adapter

Create the project folder, then choose the configuration:

```
adapter html5-single-file
```

The adapter is not decoration. It fixes what the core deliberately leaves open: the
prompt format the implementer receives, whether a `Keep` list is required, whether
thresholds are mandatory or only where a reviewer could disagree, which states a playtest
must exercise, the evidence a turn must carry, and what counts as done. Pick `revelo` for
a reviewed turn platform, `itch` for a public build, `generic` to write your own.

**Gate:** you can state, in one line, what a finished turn looks like on your platform,
and the project folder exists.

### Step 1 — State the idea

```
new game
```

The agent asks only what changes the plan: the fantasy, the core loop in one sentence,
the target (jam, slice, demo, full game), the engine or platform, the time budget, the
delivery language, and references with what you take from each. It answers with one
verdict.

| Verdict | What it means | What you do |
|---|---|---|
| `go` | Scope fits the constraints | Continue to step 2 |
| `needs-clarification` | One or two unknowns would change the plan | Answer them, rerun `new game` |
| `kill` | Scope does not fit the budget | Cut scope, then rerun |

**Written:** `.game/constitution.md`, `.game/state.md`
**Gate:** the constitution is under one page and you agree with every line of it. A
constitution you would not enforce is decoration.

### Step 2 — Write the spec

```
spec
```

Comes back with the player and the fantasy, the core loop beat by beat, the moments the
game must contain, acceptance criteria a reviewer can check, and explicit non-goals.

**Written:** `.game/spec.md`
**Gate:** every criterion can be checked by playing or measuring, and none of them says
"feels". If one does, it is not a criterion yet.

### Step 3 — Close the ambiguities

```
ask
```

At most five questions, each with concrete options and a recommendation. This is the
cheapest place in the project to be wrong, because nothing has been built.

**Gate:** no open question remains that would change architecture, art direction, or
scope. Naming and ordering decisions you can take yourself are recorded, not asked.

### Step 4 — Plan the systems

```
plan
```

Platform and engine decisions with reasons, the order systems get built (riskiest
unknown first, vertical slice before content), performance budget, and risks with a
mitigation each.

**Written:** `.game/plan.md`
**Gate:** one-way dependencies only. Two systems that each need the other are one system.

### Step 5 — Cut the work into slices

```
tasks
```

Numbered playable slices. Each one carries the behaviour it adds, its acceptance check,
what must stay intact, and the evidence type. The riskiest unknown comes first; the
default order after it is flow, loop, art, animation, audio, UI, content, balance.

**Written:** `.game/tasks.md`
**Gate:** every task is reviewable in one sitting. Anything larger is two tasks. Fix the
list now — correcting a slice costs a paragraph; correcting it after three turns costs
three turns.

### Step 6 — Iterate

The loop that consumes most of the project. Run these in order, one slice at a time.

| Order | Command | Comes back |
|---|---|---|
| 6a | `turn` | The change prompt for the next slice, in the adapter's format |
| 6b | — | The implementer (the platform's AI, or you) applies it |
| 6c | `changed` | A **preliminary** report: what was implemented, evidence base declared, validation still open |
| 6d | `test` | What the build actually does, with numbers |
| 6e | `changed` | The report is closed with the measured result: verified, partial, or failed |
| 6f | `status` | Phase, open items, and the single next command |

The order matters. `changed` before `test` is a claim, not a verdict: it describes the
implementation and says where its knowledge comes from. Only `test` turns that claim into
a measured result. A report that never reaches 6e leaves the slice open.

A `turn` prompt carries one change, the current state with whatever numbers exist, the
target, the expected result, and the acceptance check. `Keep`, the numbers, and the
no-code rule are required when the adapter requires them; a game jam with no review gate
can drop `Keep`, a pure-feel change can be judged on comparison rather than a number.

**Written:** `.game/turn-log.md` on every iteration
**Gate:** one change per iteration, and a slice closes only when `test` measured it and
the closed report is written — the measurement alone is not the gate. A `partial` or
`failed` verdict still closes the iteration; it leaves the slice open as the next item. A
screenshot never closes a slice on its own.

### Step 7 — Fix what breaks

```
diagnose
```

Only when the build misbehaves. Returns the symptom, a hypothesis, the location in the
source, the concrete value that produces it, the proposed change, and how to verify it.

If the same kind of adjustment has already failed once, the base is wrong: change the
structure, not the number.

**Gate:** one hypothesis per attempt. Repeating the previous adjustment without a new
hypothesis will fail the same way.

### Step 8 — Ship

```
ship
```

Runs the adapter checklist and prints PASS or FAIL per item: every acceptance criterion
executed on the target build, evidence bound to the submitted version, each submission
field language-scanned separately, references listed with source and what was taken from
each.

**Written:** `.game/checklist.md`
**Gate:** zero FAIL. One wrong field is enough to lose a finished build — that is the
failure this pack was written after.

### The short version

```
adapter revelo
new game      -> go
spec          -> criteria a reviewer can check
ask           -> 5 questions, answered
plan          -> system order, riskiest first
tasks         -> playable slices
turn          -> change prompt
changed       -> preliminary report
test          -> measured result, the evidence the closed report records
changed       -> report closed: verified / partial / failed
diagnose      -> only when broken
ship          -> PASS on every gate
```

A jam prototype finishes around step 6 with one or three iterations. A vertical slice is
step 6 repeated ten to twenty times. The steps before the loop are cheap; the loop is
where your budget goes, which is why the slices are cut before it starts.

## Status

Version 0.1.0 — draft. No game build is modified by this pack; it only directs, measures,
and reports.

**Not validated on a real game yet.** Read this before you rely on it:

- The thresholds in the examples (frame time, durations, "loses the first round and wins
  by the third attempt") are illustrations, not standards. Take them from your game.
- The turn counts in the scope ladder are estimates from one project, not a budget.
- No claim here has been tested by a second person on a second platform.

### What would make it validated

| Test | Pass condition |
|---|---|
| Blind retrotest at the point before game-turn-132 | The evaluator, with no knowledge of the rejection, flags the foreign word before submission |
| Same retrotest, repeated | Zero false PASS on the per-field language scan, on every run |
| Prospective test on a different platform | A slice delivered with every acceptance criterion executed, not inspected |
| Use cost | Iterations, wall time, and whether a real user abandons the pack mid-project |
| Escaped defects | Defects found after submission, and how many iterations before they were introduced |

A pack that catches the known failure once proves nothing. It is validated when it
catches it every time and does not cost more than it saves.

## Credits and license

Method derived from GitHub Spec Kit (MIT). Rules marked `lessons` come from a real
delivery and are kept because they prevented a repeat failure.

MIT.

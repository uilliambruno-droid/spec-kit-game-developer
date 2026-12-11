# Commands

The user types a short command; the agent maps it to a phase, runs that phase, and
reports against its gate.

## Rules

1. A command without extra context uses the last saved state in `.game/state.md`.
2. Nothing in the project is overwritten without an explicit request.
3. A command that needs a missing earlier artifact says so and offers the command that
   produces it, instead of guessing.
4. Output goes to `.game/`, unless the user asks for chat only.
5. Every command ends with the gate result: PASS, FAIL, or pending with the reason.

## Command table

| Command | Aliases | Phase | Reads | Writes |
|---|---|---|---|---|
| `new game` | `jogo novo`, `intake` | Intake | the idea, references, constraints | `constitution.md`, `state.md` |
| `spec` | `spec` | Spec | constitution, idea | `spec.md` |
| `ask` | `duvidas`, `clarify` | Clarify | spec | questions in chat |
| `plan` | `plano` | Plan | spec, constitution | `plan.md` |
| `tasks` | `tasks` | Tasks | plan, spec | `tasks.md` |
| `turn` | `turno`, `prompt` | Implement | tasks, state, last turn | change prompt in chat, `turn-log.md` |
| `changed` | `mudou`, `report` | Implement | build, notes, turn log | change report in chat, `turn-log.md` |
| `test` | `testar`, `playtest` | Play | the build | observations with numbers |
| `diagnose` | `diagnostico`, `bug` | Diagnose | symptom, build, source | cause, fix, verification |
| `status` | `status`, `where` | any | `state.md`, `turn-log.md` | nothing |
| `ship` | `fechar`, `deliver` | Converge | build, checklist | `checklist.md`, PASS/FAIL |
| `adapter` | `adapter <name>` | any | `adapters/` | `state.md` |

## Command detail

### `new game`

Ask only what changes the plan: fantasy, core loop, target (jam, slice, demo, full),
engine or platform, delivery channel, time budget, team size, delivery language, and
references. Then give the intake verdict with its reasons. Write the constitution with
the pillars and constraints, and record the adapter.

### `spec`

Write the spec for the player: fantasy, loop, moments, acceptance criteria, non-goals.
Every criterion observable from outside the game, with a threshold where a reviewer
could disagree. No implementation detail.

### `ask`

List at most five open questions, each with two or three concrete options and a
recommendation. Never ask what the state, the spec, or the references already answer.

### `plan`

Platform and engine decisions with reasons, system build order, performance budget,
risks with mitigation, and the slice that proves the loop first. One-way dependencies
only.

### `tasks`

Numbered playable slices, each with behaviour, acceptance check, `Keep`, and evidence
type. Order: flow, loop, art, animation, audio, UI, content, balance. Flag any task
that cannot be reviewed in one sitting as two tasks.

### `turn`

The change prompt for the next iteration, in the adapter's format. One change, current
state with numbers, target, expected result, acceptance threshold, `Keep` list. No
code, no internal identifier, no bundled problems. Refuse to write it when the previous
iteration has no saved state or no evidence.

### `changed`

The change report for the current build. Describe what was implemented in response to
the prompt, declare the evidence base per claim, list findings outside the requested
scope separately, and end with the next step. Never describe a screenshot as proof of
behaviour.

### `test`

Open the build, play from the first input through the loop, one failure, and one
victory, with the console open. Report what was observed and the numbers that support
it: durations, positions, scales, frame timing, HUD overlap, latency.

### `diagnose`

Symptom, hypothesis, location in the source, the concrete value that causes it,
proposed change, verification. If a previous adjustment of the same kind failed, say
so and propose a structural change instead of another number.

### `status`

Current phase, adapter, last gate result, open items, and the single next command.

### `ship`

Run the adapter checklist and print PASS or FAIL per item, including the language scan
of every submission field and the reference list with source and use. A build with any
FAIL is not submitted.

### `adapter`

Switch or inspect the platform configuration. Say what changes in prompt format,
evidence requirements, and the definition of done.

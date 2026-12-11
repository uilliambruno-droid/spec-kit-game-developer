# Commands

The user types a short command; the agent maps it to a phase, runs that phase, and
reports against its gate.

This pack never changes the build. There is no `implement` command: implementation is
done by the platform's own AI, another agent, or the user. The commands here decide,
direct, measure, and report.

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
| `changed` | `mudou`, `report` | Implement | build, notes, turn log | change report in chat (preliminary, then closed), `turn-log.md` |
| `test` | `testar`, `playtest` | Play | the build | observations with numbers, the measurement the closed report records |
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
Every criterion observable from outside the game, with a threshold or a reproducible
comparison where a reviewer could disagree. No implementation detail.

### `ask`

List at most five open questions, each with two or three concrete options and a
recommendation. Never ask what the state, the spec, or the references already answer.

### `plan`

Platform and engine decisions with reasons, system build order, performance budget,
risks with mitigation, and the slice that proves the loop first. One-way dependencies
only.

### `tasks`

Numbered playable slices, each with behaviour, acceptance check, evidence type, and a
`Keep` list when the adapter requires one. The riskiest unknown comes first. The default
order after it is flow, loop, art, animation, audio, UI, content, balance; when the risk
rule and the default order disagree, the risk rule wins. Flag any task that cannot be
reviewed in one sitting as two tasks.

### `turn`

The change prompt for the next iteration, in the adapter's format. One change, current
state with the numbers that exist, target, expected result, and an acceptance check:
a threshold where a number fits, a reproducible comparison where none does, and a
`Keep` list when the adapter requires one. Code, function names, and internal identifiers
appear only when the adapter allows them. No bundled problems. Refuse to write it when
the previous iteration has no saved state or no evidence.

### `changed`

The change report for the current build, in two states:

- **Preliminary** — written before the build is run: what was implemented in response to
  the prompt, with the source of each claim (notes, code inspection, nothing measured
  yet). Its first line says `preliminary, not yet verified`.
- **Closed** — rewritten after `test`: the measured result, verified / partial / failed,
  with what remains.

The **iteration** closes on the closed report, whatever its verdict; the **slice** does
not. `verified` closes both. `partial` and `failed` close the iteration and leave the
slice open as the next item in `state.md` and `turn-log.md`.

Describe what was implemented, list findings outside the requested scope separately, and
end with the next step. Never describe a screenshot as proof of behaviour.

### `test`

Open the build, play the states the adapter requires — normally the first input, the
core loop in motion, and one of each outcome the spec names, such as a win and a loss —
with the console open. Report what was observed, with the numbers that support it where a
suitable measure exists — durations, positions, scales, frame timing, HUD overlap,
latency — and a comparison a reviewer can repeat where no number fits, such as two
side-by-side captures judged on the same stated point.

`test` is the only command that measures, but it does not close the iteration on its own:
the iteration closes on the **closed** report written after it, with `turn-log.md` updated
to match. `changed` alone never closes it, and neither does a measurement with no closed
report.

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

---
name: game-iteration-brief
description: Writes the change prompt and the change report.
version: 0.2.0
license: MIT
platforms: [linux, macos, windows]
metadata:
  tags: [Prompting, Change Report, Evidence, Iteration]
  related_skills: [game-playtest-diagnose, game-dev-pipeline]
---

# Game Iteration Brief

The contract of one iteration, in two artifacts: the prompt the implementer receives,
and the report the director receives.

## When to use

- Before any implementation work: write the change prompt.
- After a build comes back: write the change report.
- The user asks what to send next, or what changed.

## Part 1 — The change prompt

Template: `templates/change-prompt.md`. Format labels come from the adapter; the
elements do not.

### Required elements

1. **One change.** A single observable difference. Two independent problems are two
   prompts.
2. **Current state**, with numbers where they exist: "the first shot lasts about 7.5
   seconds", "the camera sits 12 units up". Where no number exists, a concrete
   observation a reviewer could repeat. The adapter decides whether a number is
   mandatory.
3. **Target** — the exact surface, value, or behaviour to alter. Name the object, the
   screen, or the system. Never "the visuals".
4. **Expected result**, described as the player would see or feel it.
5. **Acceptance check** — checkable by a reviewer without reading code. A threshold where
   one exists; a stated comparison where the change is about feel.
6. **Keep**, when the adapter or project requires it: what must not change — camera, HUD,
   controls, loop, audio, timing, layout. This list prevents the second iteration spent
   undoing the first. Without a list, state the intent in one line.
7. **No code, no function names, no line numbers, no internal identifier**, unless the
   adapter explicitly permits implementation detail.

### Wording rules

- Verbs that name a change. Not "improve", not "fix", not "polish" alone.
- Numbers instead of adjectives.
- Present tense for the current state, imperative for the change.
- One paragraph per idea; short lines; no marketing tone.

### Escalation rule

If a previous fine adjustment of the same kind did not change perception, do not send
another number. Send a structural change: proportions, camera model, scale of the field,
base model of the character — and say why.

## Part 2 — The change report

Template: `templates/change-report.md`.

Answer: what was implemented in response to the prompt, and what is still wrong.

### Two states, and which one you are writing

| State | When | First line |
|---|---|---|
| **Preliminary** | Before the build is run | `preliminary, not yet verified` |
| **Closed** | After `test` measured it | `verified`, `partial`, or `failed` |

The report is not a verdict until the playtest exists. Writing "done" in the preliminary
state is the failure this rule prevents: the report describes an attempt, the playtest
describes a game.

### Evidence base per claim

| Base | Used for |
|---|---|
| **Notes** | What was declared by the implementer or the platform |
| **Code inspection** | What the source intends to do |
| **Runtime test** | What the build actually does, with measurements |

Every claim carries one. When two conflict, the runtime wins.

### Rules

1. Describe the implementation, not the screenshot. A still image proves appearance at
   one instant, never movement, timing, or accepted input during an overlay.
2. If the build was not run, say "runtime not verified" in the same sentence as the
   claim, and do not dress code inspection as validation.
3. List findings outside the requested scope separately, so the director can tell the
   iteration's scope from new discoveries.
4. Include the concrete number that explains a remaining defect — the value that causes
   it, not only the symptom.
5. End with the next step, in one line.
6. Keep it short. A reviewer reads it once.

`lessons`: a generic, machine-sounding report is rejected by human review and teaches
nothing. The report is the record of judgement, not a summary of effort.

## Combined delivery

When the adapter expects both in one turn, output them in this order: change report for
the current build, then the change prompt for the next. Never send the next prompt while
the current iteration is unsaved or unverified, unless the user accepts it — say so
explicitly when it happens.

If the same turn covers a prompt and a report, the report is still preliminary until
`test` runs. Mark it as such; do not leave a preliminary report looking final in the log.

## Output

- In chat: the two blocks, ready to copy.
- `.game/turn-log.md`: one row — iteration, change prompt reference, expected delta,
  evidence base, outcome, next step.

## What this skill never does

- It does not edit the build.
- It does not claim a test that was not run.
- It does not combine two problems to save a turn.

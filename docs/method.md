# The method

Why this pipeline exists, what each phase must prove, and what counts as evidence.

## The problem it solves

An AI agent builds games fast and lies about them slowly. It reports a feature as
finished because the code exists, shows a screenshot as proof of a mechanic, and
summarises its own work in a sentence no reviewer can verify. Three specific failures
repeat:

1. **Work without a target.** Prompts that say "improve" or "fix the camera" produce
   changes nobody asked for and force a second iteration to undo them.
2. **Evidence without a base.** "The animation works" from a static image, or from
   reading the code, or from trusting the agent's own note.
3. **A good game delivered badly.** A build passes every in-game check and is still
   rejected because a submission field had the wrong language, a reference was
   missing, or a turn was never saved.

The pipeline attacks these three, in that order.

## Phase 0 — Intake and assessment

Convert a wish into a scoped decision. Capture: the fantasy (what the player should
feel), the core loop in one sentence, references with what is being taken from each,
the target (jam, vertical slice, demo, full game), the constraints (time, one person
or a team, engine, platform, delivery language), and the non-goals.

Output one verdict:

- **go** — scope fits the constraints; continue.
- **needs-clarification** — one or two unknowns would change the plan; list them.
- **kill** — scope does not fit; say what would have to change.

A documented stop is a good outcome. It costs nothing and saves the whole budget.

## Phase 1 — Constitution

Short, once per project: the pillars of the experience, the hard constraints, the
delivery language, and the definition of done. Everything later is judged against it.
Keep it under a page. A constitution nobody rereads is decoration.

## Phase 2 — Spec

Written for a player, not for a compiler. Contents:

- **Player and fantasy** — who plays, what they feel, why it is fun.
- **Core loop** — the repeating action, in one sentence, then the beat-by-beat.
- **Moments** — the specific beats the game must contain: the first input, the first
  failure, the first win, the ending. A game with no loss state, or no conventional
  ending, names its own equivalent beats — the first plateau, the first reveal, the
  point where the player stops.
- **Acceptance criteria** — observable from outside, with a threshold where one exists.
- **Non-goals** — what the game deliberately does not do.

### Acceptance criteria rules

1. Observable by playing, or by measuring the build. "Feels responsive" is not a
   criterion; "the jump starts within 100 ms of the key press and reaches apex in
   0.35 s" is.
2. One criterion, one check.
3. A threshold, or a reproducible comparison, wherever a reviewer could disagree.
4. Written before the work, not after it.

## Phase 3 — Clarify

Collect the ambiguities the spec exposed, at most five, and close them with the user.
Do not guess on anything that changes architecture, art direction, or scope. Guessing
on names, order, or formatting is fine and is recorded as a decision.

## Phase 4 — Plan

Technical decisions and their reasons: engine or platform, rendering approach, input
model, audio approach, save model, asset pipeline, performance budget. Then the system
build order, which follows risk: the riskiest unknown is built first, and the vertical
slice proves the loop before content is produced.

Dependency direction is one way. Two systems that each need the other are one system.

## Phase 5 — Tasks

A task is a playable slice, not a file change. Each task carries:

- the user-visible behaviour it adds,
- its acceptance check,
- what must stay intact, when the adapter or project asks for a `Keep` list,
- the evidence type the adapter demands.

**Risk sets the order.** The task that answers the biggest unknown comes first. The
sequence below is the default when nothing is riskier than the rest: flow and screens,
then core loop, then art, then animation, then audio, then UI and polish, then content
and balance. When the risk rule and the default order disagree, the risk rule wins and
the reason is written down.

A task small enough to review in one sitting is the target. When two problems are
independent, they are two tasks — bundling them makes cause and effect unreadable.

## Phase 6 — Implement, play, tune

The inner loop. Per iteration, in this order:

1. **Change prompt** — what the implementer must do. One change, current state with
   whatever numbers exist, the target, the expected result, the acceptance check. What
   the implementer may not receive — code, internal identifiers — and whether a `Keep`
   list is mandatory are set by the adapter, not by this method.
2. **Preliminary report** — what the implementer says changed, with the source of each
   claim. This is a claim, not a verdict, and it says so in its first line.
3. **Playtest** — the build is run and the claim is measured. Without this step the
   iteration is open, whatever the report says.
4. **Closed report and log entry** — the measured result: verified, partial, or failed,
   with what remains. Only this closes the iteration. The verdict decides the slice, not
   the iteration: `verified` closes the slice, while `partial` and `failed` close the
   iteration and leave the slice open as the next item.

`game-iteration-brief` owns the format of 1, 2 and 4; `game-playtest-diagnose` owns 3.
Adapt the labels per adapter; the sequence is what keeps the report honest.

### The evidence ladder

| Level | Base | Proves |
|---|---|---|
| 1 | Turn notes, agent summary | Only that someone claimed it |
| 2 | Static screenshot or video frame | Appearance at one instant |
| 3 | Code inspection | Intent in the source |
| 4 | Build executed and measured | Behaviour, timing, and regression |

A claim is only as strong as its level. State the level. Never present level 1 or 2
as level 4.

## Phase 7 — Diagnose

When the build misbehaves: symptom, hypothesis, location in the source, the concrete
value that produces it, the proposed change, the verification. Repeat the same
adjustment without a new hypothesis and the next iteration will fail the same way.

When fine adjustments stop changing perception, the base is wrong: change the
structure — proportions, camera model, scale of the field — instead of the number.

## Phase 8 — Converge and ship

Convergence is a criterion, not a mood. The build is done when:

- every acceptance criterion in the spec has been executed on the target build,
- the evidence is bound to the submitted version,
- the adapter checklist passes, including the language scan on every submission field,
- references are listed with source and what was taken from each.

A failed gate is recorded with its reason, so the next project inherits the rule.

## Scope ladder

| Target | Proves | Typical size |
|---|---|---|
| Jam prototype | The loop is understandable | Hours, 1–3 iterations |
| Vertical slice | The loop is fun at final quality | Days, 10–20 iterations |
| Demo | The loop plus a hook and an ending | Weeks, 20–40 iterations |
| Full game | Retention and content | Months, continuous |

Declare the target at intake. Every later scope question is answered against it.

## Roles

The director judges, describes, and decides. The implementer builds. The analyst
reads the build and measures it. Keeping analysis separate from implementation is what
makes the change report trustworthy: the agent that wrote the code is the worst
witness that the code works.

---
name: game-brief-spec
description: Turns a game idea into a tested spec and constitution.
version: 0.2.0
license: MIT
platforms: [linux, macos, windows]
metadata:
  tags: [Game Design, Spec, Intake, Acceptance Criteria]
  related_skills: [game-dev-pipeline, game-plan-tasks]
---

# Game Brief and Spec

From a wish to something testable. Covers Intake, Constitution, Spec, and Clarify.

## When to use

- A new game, a new feature, or a pivot.
- Requirements exist only as a vague idea, a mood board, or a reference game.
- Nobody can say yet what "done" means.

## Step 1 — Intake

Capture only what changes the plan:

1. **Fantasy** — what the player should feel, in one sentence.
2. **Core loop** — the repeating action, in one sentence.
3. **Target** — jam prototype, vertical slice, demo, or full game.
4. **Engine or platform** and **delivery channel**.
5. **Constraints** — time, people, budget, delivery language.
6. **References** — game or work, plus what is taken from each.
7. **Non-goals** — what this deliberately is not.

Give a verdict with reasons:

- **go** — the scope fits the constraints.
- **needs-clarification** — one or two unknowns would change the plan; list them.
- **kill** — the scope does not fit; say what would have to change.

`lessons`: a documented stop is a valid outcome. A wrong scope costs every later
iteration.

## Step 2 — Constitution

Under one page: pillars of the experience, hard constraints, delivery language, and the
definition of done. Write it once; judge everything later against it. Template:
`templates/constitution.md`.

## Step 3 — Spec

Write for a player, not for a compiler. Template: `templates/spec.md`.

- Player and fantasy.
- Core loop: the sentence, then the beat-by-beat.
- Moments the game must contain: the first input, the first failure, the first win, the
  ending — or, for a genre without those, its own beats: the first success, the first
  plateau, the reveal, the point where the player stops.
- Acceptance criteria.
- Non-goals.
- Open questions, carried into Clarify.

### Acceptance criteria

| Bad | Good |
|---|---|
| "Feels responsive" | "Jump starts within 100 ms of the key press" |
| "Camera looks right" | "Camera keeps the player at 30–40% of screen height, no clipping at arena edges" |
| "Nice art" | "Every screen renders at final quality, flat colours, no placeholder rectangles" |
| "Good difficulty" | "A first-time player loses the first round and wins by the third attempt" |

Rules: observable from outside the game; one criterion per check; a threshold where a
reviewer could disagree and a number exists; written before the work, not after. A
criterion about feel is a stated comparison the reviewer can repeat, not an adjective.

`lessons`: a criterion that cannot be checked without reading the code is not an
acceptance criterion.

## Step 4 — Clarify

At most five questions, each with two or three options and a recommendation. Ask only
what changes architecture, art direction, or scope. Decide the rest yourself and record
it as a decision in the spec.

## References

For each reference, one line: source, and what was taken. Visual style, a mechanic, a
pacing idea, an audio approach. Never an asset under copyright. If an asset is needed,
use own work, generated art, or a licensed/public-domain source, and record it.

`lessons`: a reference list with sources and uses is part of a serious delivery, and it
is the cheapest thing to get right at intake.

## Output

- `.game/constitution.md`
- `.game/spec.md`
- `.game/state.md` updated with target, adapter, phase, gate result
- In chat: the verdict, the five questions if any, and the next command

## What this skill never does

- It does not plan the technical work. That is `game-plan-tasks`.
- It does not accept "make it fun" as a criterion.
- It does not write a spec longer than the game's actual scope.

---
name: game-plan-tasks
description: Turns a game spec into a technical plan and slices.
version: 0.2.0
license: MIT
platforms: [linux, macos, windows]
metadata:
  tags: [Game Development, Planning, Tasks, Risk]
  related_skills: [game-brief-spec, game-iteration-brief]
---

# Game Plan and Tasks

Technical decisions, then the playable slices that build them.

## When to use

- A spec exists and the work must be sequenced.
- The user asks for a plan, a roadmap, an order of systems, or a task list.
- An existing plan needs a consistency check against the spec.

## Step 1 — Analysis before planning

Compare spec against constitution and report contradictions in one line each:

- a criterion that the constraints make impossible,
- a moment that no task could produce,
- a non-goal that the plan quietly reintroduces,
- a pillar with no criterion behind it.

Fix the contradiction in the spec, not in the plan.

## Step 2 — Plan

Template: `templates/plan.md`.

- **Engine, platform, delivery channel** — with the reason, and the one alternative
  rejected.
- **Rendering, input, audio, save, asset approach** — one line each, with the
  constraint it satisfies.
- **Performance budget** — target frame time, memory, build size, load time.
- **System build order** — riskiest unknown first. The vertical slice proves the loop
  before content exists.
- **Dependencies** — one direction only. Two systems that each need the other are one
  system.
- **Risks** — what could sink the project, and the cheapest early test that would
  reveal it.

## Step 3 — Tasks

Template: `templates/tasks.md`.

A task is a playable slice, not a file change. Each one carries:

| Field | Content |
|---|---|
| Behaviour | What the player can do or see that they could not before |
| Acceptance | One check, observable; a threshold where one exists |
| Keep | What must stay intact, when the adapter requires it |
| Evidence | What the adapter requires: run, measure, screenshot, recording |
| Size | One review sitting |

### Order that works

**Risk sets the order.** Whatever answers the biggest unknown is built first. The list
below is the default when nothing is riskier than the rest; when the risk rule and the
list disagree, the risk rule wins and the reason is recorded in `plan.md`.

1. Flow and screens: intro, menu, how to play, settings, level select, pause, ending.
2. Core loop: the action, the target, the resolution, win and loss.
3. Art: final quality, consistent direction.
4. Animation: timing, easing, feedback.
5. Audio: effects, music, transitions, reactive layers.
6. UI and polish: HUD, readability, transitions, accessibility.
7. Content and balance: levels, difficulty curve, a full playthrough.

## Rules

1. One problem per iteration. Bundled problems make cause and effect unreadable.
2. A task that cannot be reviewed in one sitting is two tasks.
3. Every task states what must not change: a `Keep` list when the adapter asks for one,
   one sentence when it does not.
4. No internal identifier in anything that leaves the project for an implementer.
5. Estimate in iterations, not hours, and say so.
6. When a task depends on a decision not yet made, that decision is the task.

`lessons`: splitting a visual fix into separate iterations — camera, then scale, then
environment — preserved the history and isolated the cause. Bundling them would have
hidden which change fixed or broke the picture.

## Output

- `.game/plan.md`
- `.game/tasks.md`
- In chat: the contradiction list, the first three tasks, and the next command

## What this skill never does

- It does not write prompts. That is `game-iteration-brief`.
- It does not plan content before the loop is proven.
- It does not promise a schedule it cannot support.

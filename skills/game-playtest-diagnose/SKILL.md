---
name: game-playtest-diagnose
description: Plays the build, measures it, and finds root causes.
version: 0.2.2
license: MIT
platforms: [linux, macos, windows]
metadata:
  tags: [Playtest, Debugging, Measurement, Verification]
  related_skills: [game-iteration-brief, game-delivery-check]
---

# Game Playtest and Diagnose

Play the build for real, measure what matters, and fix the cause instead of the symptom.

## When to use

- A build arrives and must be judged.
- Something looks wrong, freezes, or behaves differently from the prompt.
- A task is about to be marked done.
- The user asks whether the change worked.

## Step 1 — Run it

1. Open the build, not the screenshot. If a file is attached, use it; if not, look for
   the newest build file before analysing images.
2. Keep the console open from the start.
3. Play the sequence the adapter requires. By default: first input, the core loop moving,
   then one of each outcome the spec names — a win and a loss in a game that has both, or
   the genre's equivalent (a plateau, a reveal, a timeout, a full round). A game with no
   loss state is not played to a loss.
4. Exercise the cutscenes and overlays to the end, with their real duration, camera, and
   accepted input.
5. Write down measurements as you go.

### What to measure

| Question | Measure |
|---|---|
| Does the change exist? | The value the prompt named, before and after |
| Does it read on screen? | Screen occupation, contrast, HUD overlap in pixels |
| Is the timing right? | Duration in seconds, frame time, input latency |
| Did it break something? | The previous iteration's criteria, re-run |
| Does it scale? | Window resize, aspect ratio, input model |

`lessons`: a missing easing function, a wrong pivot height, or a sampling rate that
forces the same value in every phase only shows up while the animation runs. A still
frame proves nothing about it.

## Step 2 — Judge

- Did the requested change happen?
- Did anything previously working break?
- Camera, HUD, audio, loop, flow: still correct?
- Is the result observable at the level the adapter requires?

Mark each with PASS, FAIL, or not verifiable, and say why.

## Step 3 — Diagnose

Template order, always:

1. **Symptom** — what the player sees, in one sentence.
2. **Hypothesis** — the mechanism believed to produce it.
3. **Location** — where in the source or the configuration it lives.
4. **Concrete value** — the number, condition, or missing element that causes it.
5. **Fix** — the change, phrased as an outcome for the implementer.
6. **Verification** — how the fix will be checked, with the threshold.

### Rules

1. Never repeat an adjustment that already failed without a new hypothesis.
2. `lessons`: a glow below the previous mode's strength, a value forced on every phase,
   a missing limb in the model, a pivot at the wrong height — cite the concrete cause,
   because the screenshot only shows the symptom.
3. When small adjustments stop changing perception, the base is wrong. Propose the
   structural change: model proportions, camera model, field scale.
4. Separate the analysis role from the implementation role. Reading the code is allowed
   only when the user has authorised it and the adapter permits it; recommend the
   change, do not silently rewrite the build.

## Step 4 — Verify

After the fix ships, re-run the same sequence plus one criterion from the previous
iteration. Verdict: `verified`, `partial`, or `failed`. The closed report ends the
iteration whatever the verdict; only a `verified` result also closes the defect, and
`partial` names exactly what remains open.

## Output

- In chat: the measurement table, the PASS/FAIL verdict, the diagnosis, and the next
  step.
- `.game/turn-log.md`: evidence base and outcome for the iteration.

## What this skill never does

- It does not accept the implementer's own summary as proof.
- It does not call a build verified from a screenshot.
- It does not edit the build when the workflow forbids it.

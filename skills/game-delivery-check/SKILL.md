---
name: game-delivery-check
description: Checks a game build against release gates.
version: 0.2.0
license: MIT
platforms: [linux, macos, windows]
metadata:
  tags: [Delivery, Checklist, Language Scan, Release]
  related_skills: [game-playtest-diagnose, game-dev-pipeline]
---

# Game Delivery Check

Convergence is a criterion, not a mood. This skill decides whether a build may be
submitted, and proves it item by item.

## When to use

- The user asks whether the game is done, or wants to submit.
- A task group closes.
- A delivery was rejected and needs a postmortem.

## Step 1 — Criteria

For each acceptance criterion in the spec: executed on the target build, PASS or FAIL,
with the measurement. A criterion never executed is FAIL, not "probably fine".

## Step 2 — Evidence bound to the version

The evidence must belong to the exact build being submitted: file name or build id,
date, and the measurements taken from it. Evidence from an earlier version is not
evidence.

## Step 3 — Adapter checklist

Run `templates/checklist.md` with the adapter's items. Each line is PASS or FAIL, never
"OK". Three items apply whenever the delivery has them:

### Language scan

Required whenever a submission has text fields. Check every field separately, one at a
time:

1. Is the required language correct for this field?
2. Is there a word, phrase, or fragment from another language left in it?
3. Is there a leftover from a copy-paste that belongs to another field?
4. Is the reference list present, with source and what was taken from each?

Record PASS or FAIL per field, not one verdict for everything.

`lessons`: an entire delivery was rejected because one field that had to be in English
carried a single word copied from Portuguese. The scan costs one minute and one field at
a time; a whole-delivery glance misses it.

### References

Source plus use, one line each. No copyrighted asset. Generated or licensed assets
recorded with their origin.

### Scope

What was delivered matches what was declared at intake, or the difference is stated.

## Step 4 — Verdict

Before the verdict, one check across the project: every iteration in the turn log is
`closed`. A `preliminary` row means a change was never measured, and the build carries an
unverified claim into submission.

- **Ready** — every gate PASS and no open iteration.
- **Not ready** — list the FAILs with the command that fixes each one.
- Never partial-submit.

## Step 5 — Postmortem on a rejection

When a delivery or a turn is rejected:

1. Name the gate that should have caught it.
2. Add or tighten that gate here, in the adapter, or in the skill that missed it.
3. Record the update in the project log.

A rejection that does not change a gate will repeat.

## Output

- `.game/checklist.md` updated with PASS/FAIL per item.
- In chat: the verdict, the FAIL list with the fixing command, and the postmortem line
  when a rejection happened.

## What this skill never does

- It does not submit anything. Submission is the director's action.
- It does not accept "looks good" as a gate result.
- It does not let a rejected delivery pass unchanged.

# Adapter: template

Copy this file to `adapters/<name>.md` and fill it in. Ten fields, one page. If a field
does not apply, write "n/a" rather than deleting it — the absence is information.

## 0. What every adapter must decide

The core method leaves these open on purpose. An adapter that does not answer them is
incomplete, because the agent will otherwise assume the strictest setting:

| Decision | Options |
|---|---|
| Prompt format and labels | `Goal/Do/Keep`, `Objective/Acceptance`, ticket + Definition of Done |
| `Keep` list | required, optional, or replaced by one sentence |
| Numbers and thresholds | mandatory in every prompt, or only where a reviewer could disagree |
| Implementation detail in prompts | forbidden, permitted, or required (pair-programming workflows) |
| Playtest states | the spec's own beats, or win and loss, or a recording of the full loop |
| Evidence per iteration | notes, screenshot, recording, measured run, or none |
| Who implements | platform AI, another agent, the user |
| Definition of done | the exact checkable list |

## 1. Context

Where the game is built, who implements the change, who reviews it, and whether turns
are paid or limited.

## 2. Iteration prompt format

The labels the platform expects, and the required elements: one change, current state
with numbers, target, expected result, acceptance threshold, `Keep`.

## 3. Hard limits

Iteration count, prompt length, file size, delivery window, allowed assets, allowed
libraries. Anything that can invalidate an otherwise good build.

## 4. Technical constraints

Engine, file layout, network rules, offline requirement, input model, target resolution,
performance budget.

## 5. Evidence per iteration

What must be captured and what counts: run, measurement, screenshot, recording, console
log. State which of these the reviewer actually checks.

## 6. Evidence for delivery

What the final submission needs: recording, rubrics, references, changelog, build archive.

## 7. Language

The language required per field — prompts, reports, notes, page text, code comments.
Name each field separately, because a mixed rule is how a delivery gets rejected.

## 8. Definition of done

The exact list that makes a build submittable, in checkable form.

## 9. Known rejection causes

Observed failures, one line each, with the rule that prevents the repeat.

## 10. Checklist

The PASS/FAIL items for `game-delivery-check`, ready to paste.

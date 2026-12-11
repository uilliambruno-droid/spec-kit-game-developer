# Adapter: Revelo

A paid game-build platform: a reviewing AI implements changes inside the platform, the
director submits turn by turn, and human review scores each turn and the final delivery.

| Decision | This adapter |
|---|---|
| Prompt format | `Goal` / `Do` / `Keep` + acceptance check |
| `Keep` list | required, not optional |
| Numbers | required where a value exists |
| Implementation detail in prompts | forbidden: no code, no internal identifier, no line numbers |
| Playtest states | first input, a full round, a loss, a win, the ending |
| Evidence | preview capture, note, saved turn |
| Who implements | the platform's reviewing AI |
| Definition of done | below |

## Iteration prompt format

`Goal` / `Do` / `Keep`, plus an acceptance check. No code, no internal identifier.

- **Goal** — one sentence, the single change.
- **Do** — bullets, each naming a change; current state with numbers.
- **Keep** — everything that must not move: camera, HUD, controls, loop, audio, timing,
  other scenes.
- **Acceptance check** — measurable, checkable from the preview.

## Hard constraints

| Constraint | Why |
|---|---|
| Minimum of 20 saved turns | The finish button unlocks only after 20 |
| Capture preview, note, save turn | An unsaved turn does not count |
| Never submit before the end | Submitting delivers the whole task |
| No code in prompts | Large pasted code is rejected |
| No copyrighted images | Rejected attachment; use own, generated, or licensed assets |
| English in every submission field | `lessons`: a single foreign word rejected a delivery |
| Screens and flow before polish | A menu that looks like a website is rejected |

## Build rules

- One `index.html`, no network requests.
- Art drawn in code, audio via the Web Audio API.
- Desktop, keyboard and mouse.
- Fills the window and scales.
- A shortcut in Settings that plays the ending scene — this is how the reviewer checks
  the ending.

## Required screens

Intro with skip, menu (start, how to play, settings), how to play, settings with sound
and the ending shortcut, level select, battle, pause on Esc, victory with score and
medal, defeat with retry and back, ending returning to the menu.

Controls and instructions belong in How to play, never in the main menu.

## Evidence

Per turn: capture preview, note, save. Measure the values that support the note —
camera position and distance, scales, separation, HUD pixels. Static prints cannot show
timing, overlap, or accepted clicks during an overlay.

Final delivery: a 1080p video with audio covering intro, a victory, a defeat with the
fail screen, and the ending; two rubrics pointing at where each criterion appears on
screen; a reference list with source and what was taken from each.

## Definition of done

All of the above, plus: the build runs from start to at least one full enemy turn and the
following round, with the console clean, and every acceptance criterion executed rather
than inspected.

## Rejection causes seen in practice

- A field required in English carrying a word from another language.
- Pasted code in the prompt.
- A generic, machine-sounding turn note.
- An unsaved turn.
- A copyrighted image attached.
- A menu laid out like a web page.
- A rubric item with no on-screen location.

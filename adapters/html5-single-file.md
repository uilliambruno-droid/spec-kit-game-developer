# Adapter: HTML5 single file

One `index.html` that runs offline, with art and audio generated in code.

## Constraints

| Area | Rule |
|---|---|
| Files | One `index.html`; no external CSS, JS, fonts, or images |
| Network | No requests at runtime; no CDN, no webfont fetch |
| Art | Canvas or DOM drawing, SVG inline, procedural shapes |
| Audio | Web Audio API; synthesised tones and noise, no audio files |
| Input | Keyboard and mouse; touch only if declared |
| Layout | Fills the window, scales with the aspect ratio, no scrollbars |
| Performance | 60 fps target, frame time under 16.7 ms, no leak over 5 minutes |
| State | Deterministic seed where randomness affects balance |

## Iteration prompt format

`Goal` / `Do` / `Keep`. Same elements as any adapter: one change, current state with
numbers, target, expected result, acceptance threshold, what must not change. Label the
blocks as the platform requires; keep the substance.

## Evidence

| Claim | Minimum evidence |
|---|---|
| It renders | Screenshot of the running build |
| It behaves | Runtime run with console open, timings written down |
| It performs | Frame time measurement over a 60-second run |
| It is offline | DevTools network panel empty after load |
| It scales | Two window sizes, same aspect handling |

## Done

Runs by double-clicking the file, offline, with the console clean from first input
through one full loop, one failure, and one victory.

## Adapter checklist items

- Single file, no external reference.
- Console clean on load and after one full loop.
- Frame time within budget at the declared resolution.
- Window resize keeps the layout and the input mapping correct.
- Every acceptance criterion executed, not inspected.

# Change prompt — <iteration n>

Labels follow the adapter. The elements below are not optional; the adapter decides
which of them are required in full and which are one line.

## Goal

One sentence: the single change and the result it produces.

## Do

- Current state, with numbers where they exist: <"the first shot lasts 7.5 s">
- <the exact surface, value, or behaviour to change>
- <the expected result, as the player sees or feels it>

## Keep

- <camera, HUD, controls, loop, audio, timing, layout — as applicable>
- <what would be tempting to change and must not be>

## Acceptance check

<Checkable from the preview without reading code. Include a threshold where one exists,
or a comparison the reviewer can repeat.>

---

### Before sending, check

- [ ] One change only
- [ ] Current state has a number or a concrete observation
- [ ] Target names the object, screen, or system
- [ ] Acceptance is checkable without reading code
- [ ] `Keep` is filled, or the adapter does not require it and the intent is stated
- [ ] No code, no function name, no line number, no internal identifier, unless the
      adapter permits them
- [ ] Previous iteration saved and evidenced, or the risk is stated

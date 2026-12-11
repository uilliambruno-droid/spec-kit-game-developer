# Turn log — <project>

The record that lets the next iteration be judged against the last one.

| # | Build / version | Change prompt (short) | Expected delta | Report state | Evidence base | Outcome | Next step |
|---|---|---|---|---|---|---|---|
| 1 | build-001 | Add the skippable intro | Intro plays, skip works | closed | Run + timing | PASS | Menu |
| 2 | | | | preliminary | notes | NOT VERIFIED | Run `test` |

## Report state

- `preliminary` — written before the build was run
- `closed` — rewritten after `test`, with the measured result

A row is closed only when the state is `closed` and the evidence base is `run`. A closed
row may still be `PARTIAL` or `FAIL`: the iteration ends there, and the slice stays open
in the Next step column.

## Evidence base values

- `notes` — declared by the implementer or the platform
- `inspect` — code inspection
- `run` — build executed and measured
- `none` — no evidence; never a PASS

## Outcome values

`PASS`, `FAIL`, `PARTIAL` (with what remains), `NOT VERIFIED`.

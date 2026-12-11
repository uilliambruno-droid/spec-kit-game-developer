# Turn log — <project>

The record that lets the next iteration be judged against the last one.

| # | Build / version | Change prompt (short) | Expected delta | Evidence base | Outcome | Next step |
|---|---|---|---|---|---|---|
| 1 | build-001 | Add the skippable intro | Intro plays, skip works | Run + timing | PASS | Menu |
| 2 | | | | | | |

## Evidence base values

- `notes` — declared by the implementer or the platform
- `inspect` — code inspection
- `run` — build executed and measured
- `none` — no evidence; never a PASS

## Outcome values

`PASS`, `FAIL`, `PARTIAL` (with what remains), `NOT VERIFIED`.

# Tasks — <project>

One row per playable slice. A task is a behaviour the player can see, not a file change.

| # | Behaviour | Acceptance (measurable) | Keep | Evidence | Status |
|---|---|---|---|---|---|
| 1 | The intro plays and can be skipped | Intro under 22 s, skip advances within 0.2 s | Menu, loop | Run + timing | |
| 2 | The menu starts the game | Start begins the loop in 2 clicks | Art, audio | Run | |
| 3 | The core action resolves | Action resolves within 0.4 s, target reacts | HUD, camera | Run + measurement | |
| 4 | Win and loss close the round | Victory screen within 1 s of the last hit | Loop timing | Run | |
| 5 | | | | | |

## Status values

- `todo` — not started
- `doing` — prompt sent, build not returned
- `review` — build returned, evidence pending
- `done` — criterion executed and PASS, evidence bound to the version; the turn log row
  is `closed`
- `cut` — removed by a scope decision, with the reason

## Rules

- One problem per row. Two independent problems are two rows.
- A row that cannot be reviewed in one sitting is two rows.
- `Keep` is filled when the adapter requires it; otherwise state in one sentence what
  must stay intact. It is never silently empty.
- Order follows risk first, then flow, loop, art, animation, audio, UI, content, balance.

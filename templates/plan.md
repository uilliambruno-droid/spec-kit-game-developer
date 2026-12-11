# Plan — <project>

## Technical decisions

| Area | Decision | Reason | Alternative rejected |
|---|---|---|---|
| Engine / platform | | | |
| Rendering | | | |
| Input | | | |
| Audio | | | |
| Save / state | | | |
| Assets | | | |

## Budgets

| Budget | Target | Measured |
|---|---|---|
| Frame time | < 16.7 ms | |
| Memory | | |
| Build size | | |
| Load time | | |

## System build order

Riskiest unknown first. The vertical slice proves the loop before content.

1. <system> — proves <risk>
2. <system>
3. <system>

## Dependencies

One direction only. Two systems that each need the other are one system.

```
flow ──► loop ──► art ──► animation ──► audio ──► ui ──► content
```

## Risks

| Risk | Impact | Cheapest early test |
|---|---|---|
| | | |

## Consistency check against the spec

- [ ] Every acceptance criterion is achievable with these decisions
- [ ] No non-goal is reintroduced
- [ ] Every pillar has at least one criterion behind it

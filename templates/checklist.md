# Delivery checklist — <project>

Every line is PASS or FAIL. Never "OK", never "probably".

## Build

- [ ] Build runs on the target platform from a clean start
- [ ] Console clean on load and after one full loop
- [ ] Every state the spec names has been played: <win and loss, or the genre's own
      beats — first success, first plateau, timeout, full round>
- [ ] Every screen reachable and returns correctly
- [ ] Window resize / resolution behaviour correct
- [ ] Performance within the declared budget

## Criteria

- [ ] Every spec criterion executed on this version, not inspected
- [ ] Evidence bound to the build id or file name and date
- [ ] No criterion marked PASS without a measurement, or a stated comparison where no
      number exists
- [ ] Every iteration in the turn log is `closed`, none left `preliminary`

## Submission fields — one scan per field

| Field | Required language | PASS / FAIL |
|---|---|---|
| Title | | |
| Short description | | |
| Change report / note | | |
| Long description | | |
| Controls | | |
| References | | |
| Tags | | |

Per field: correct language, no foreign-language fragment, no leftover from another
field, complete.

## References

- [ ] One line per reference: source and what was taken
- [ ] No copyrighted asset attached
- [ ] Generated or licensed assets recorded with their origin

## Scope

- [ ] Delivered matches the target declared at intake
- [ ] Any difference stated explicitly

## Verdict

- **Ready** — all PASS.
- **Not ready** — list each FAIL with the command that fixes it.

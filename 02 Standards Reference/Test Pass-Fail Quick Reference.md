---
tags: [standards, testing, reference]
disclaimer: General field knowledge only — always defer to your tester's built-in autotest limits (set to the correct category/standard) as the authoritative pass/fail source on a real job.
---

# Test Pass/Fail Quick Reference

## Permanent Link vs Channel

- **Permanent Link** = the fixed cabling only (jack to panel), no patch cords. This is what you test as the installer — it's the part you actually built.
- **Channel** = permanent link + patch cords on both ends (the full end-to-end path a device actually uses). Slightly more generous limits since it includes the extra connectors, but not something you typically certify unless the client wants the full active path verified.
- Default to **Permanent Link testing** for your own termination QA — it's the honest measure of your work.

## What a certification test actually measures

| Test | What it catches |
|---|---|
| **Wiremap** | Miswires, shorts, opens, split pairs, reversed pairs — the #1 thing that fails on rushed terminations |
| **Length** | Confirms you're within the 90m permanent link limit and matches expected run length (a big mismatch flags a wiring error or bad cable path) |
| **Insertion Loss (attenuation)** | Signal loss over the run — degrades with poor termination, excessive untwist, or damaged cable |
| **NEXT (Near-End Crosstalk)** | Interference between pairs — mostly caused by excessive untwisting at the termination point |
| **Return Loss** | Signal reflected back due to impedance mismatches — bad connectors, kinks, or improper bend radius |
| **Propagation Delay / Delay Skew** | Timing differences between pairs — usually a manufacturing/cable-length issue, rarely a termination problem |

## Fastest way to fail a test (and how to avoid it)

- Untwisting a pair more than ~0.5 inch before termination → NEXT failure. Keep twists as close to the termination point as physically possible.
- Exceeding minimum bend radius → return loss / insertion loss failure. Respect manufacturer spec, roughly 4x cable OD for UTP as a rule of thumb.
- Split pairs (using wires from two different pairs for one circuit) → wiremap failure, sometimes still "works" for basic connectivity which makes it dangerous — always verify with a real wiremap test, not just a link light.

## Practice board target (from the launch plan)

Under 90 seconds per termination, **zero failed wiremaps**, before taking this to a real job. Track it in the practice log below.

## Practice Log

| Date | Termination # | Time (sec) | Wiremap Pass? | Notes |
|---|---|---|---|---|
| | | | | |

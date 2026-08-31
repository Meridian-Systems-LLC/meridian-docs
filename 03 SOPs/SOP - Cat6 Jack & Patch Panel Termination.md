---
tags: [sop, field-procedure, copper]
---

# SOP — Cat6 Jack & Patch Panel Termination

Target: **under 90 seconds per termination, zero failed wiremaps** (practice board gate from the launch plan).

## Prep
1. Confirm wiring standard for this job (default T568B unless site/client specifies T568A) — note it on the job file, stay consistent for the whole site.
2. Strip outer jacket to manufacturer spec (~1–1.5") using the jacket stripper — avoid nicking conductor insulation.
3. Do **not** untwist pairs more than ~0.5" before seating — this is the #1 cause of NEXT failures.

## Jack termination
1. Arrange pairs per the color code on the jack body (matches T568A/B legend printed on most jacks).
2. Seat each conductor fully with the punch-down tool, blade facing out, one clean strike per conductor.
3. Trim excess conductor flush.
4. Snap the load bar / dust cover per the jack's design.
5. Label immediately per `02 Standards Reference/Labeling Convention (TIA-606).md` — do not batch-label at the end of the day, do it at the point of termination.

## Patch panel termination
Same sequence as jack termination, per port. Maintain service loop (slack) behind the panel per manufacturer/rack spec — enough to re-terminate once if needed, not excessive coiled cable.

## QA before moving to the next drop
1. Visual check: no exposed/nicked conductors, jacket seated properly at the strain relief, label applied and matches both ends.
2. Wiremap test with the tone/verifier kit (see `SOP - Cable Testing & Certification.md`).
3. Log the result in `02 Standards Reference/Test Pass-Fail Quick Reference.md` practice log (practice board) or the job's Drop Schedule (real job).

## If a wiremap fails
- Re-seat before re-terminating from scratch — most failures are an incompletely seated conductor, not a wrong pair.
- If re-seating doesn't fix it, cut off and re-terminate with fresh conductor length — don't keep re-punching the same stripped end.

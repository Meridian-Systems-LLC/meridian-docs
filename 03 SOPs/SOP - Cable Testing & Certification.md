---
tags: [sop, field-procedure, testing]
---

# SOP — Cable Testing & Certification

## Setup
1. Confirm tester is set to the correct cable category (Cat5e/6/6A) and test standard before starting — wrong settings invalidate every result.
2. Connect main unit at the panel end, remote unit at the outlet end (or per your tester's labeling).

## Run
1. Run autotest (wiremap, length, and — if using a certifier like the Fluke MicroScanner2 rather than just a tone/continuity tester — insertion loss/NEXT/return loss where supported).
2. Record Pass/Fail immediately against the cable's labeled identifier — never test in batch and label from memory afterward.
3. On a **Fail**: don't move on. Diagnose per `SOP - Cat6 Jack & Patch Panel Termination.md` QA section, fix, retest same drop before starting the next one.

## Documentation
1. Save/export the test report (photo of tester screen is acceptable for a basic verifier; a real certifier like a Fluke DSX line exports a proper PDF report — that's a Year 2 tool upgrade).
2. File the result into the job's Drop Schedule table (`04 Job Templates/Job Template - Master.md`) against the matching cable ID.
3. Every drop needs a recorded result before the job is marked complete — no drop ships untested.

## Why this matters beyond "does it work"
A client or GC dispute months later ("this jack never worked") is resolved in thirty seconds if you have a dated, labeled test report on file. Without it, it's your word against theirs.

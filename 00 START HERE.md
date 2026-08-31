---
tags: [moc, index]
---

# Meridian Systems — Documentation Hub

This vault is the operating system for the business: training, field procedures, job records, registers, and admin — one place, consistent structure, fast to audit.

## Folder map

| Folder | What lives here | When you open it |
|---|---|---|
| `01 Training/` | Course notes (Copper now, Fiber once CFOT/Fiber U starts) | Study time, weekly review |
| `02 Standards Reference/` | Cheat sheets for TIA-568/606/569, NEC 800/770/725, glossary, labeling convention, test pass/fail quick reference | Before quoting, during termination/testing, prepping for CFOT |
| `03 SOPs/` | Step-by-step field procedures | Before and during every job |
| `04 Job Templates/` | Master job doc, proposal template, change order template | Start of every quote / every job |
| `05 Registers/` | Tool Register, Incident Register | Ongoing — update same day, every time |
| `06 Business Admin/` | Certification ladder, insurance/compliance tracker, business status snapshot | Weekly admin check |
| `07 Jobs/` | One file per real job, copied from the Job Template | Every job, start to close |

## The workflow (why this order matters)

**Before a job:** open `04 Job Templates/Job Template - Master.md`, duplicate it into `07 Jobs/`, rename `YYYY-MM-DD_ClientName.md`, fill in scope from the signed proposal. Pull the relevant `03 SOPs/` file and `02 Standards Reference/Labeling Convention (TIA-606).md` before you leave for site.

**On site:** `03 SOPs/SOP - Site Walkthrough & Pre-Job Survey.md` first, then the termination/testing SOPs as you work. Log drops, materials, and photos directly into the job file as you go — not from memory that night.

**Closing a job:** run `03 SOPs/SOP - Job Closeout & Documentation Handoff.md`. Test reports attached, labeling verified, client sign-off captured, punch list cleared or logged.

**Anything breaks, gets damaged, or a tool goes missing:** log it in `05 Registers/` the same day. This is what makes you look like a crew, not a guy with a truck, when a GC or property manager asks for your safety/quality paperwork.

**Weekly:** 15-minute pass — promote anything recurring from job notes or training captures into the Glossary or Standards Cheat Sheet, so the reference material gets sharper over time instead of just growing.

## Why this exists (the actual payoff)

Every one of these templates exists because it removes a bottleneck later:
- A consistent **labeling convention** applied from job #1 is the "documentation wedge" that differentiates you from solo competitors — GCs and property managers can audit your work in minutes instead of tracing cable by hand.
- The **Job Template** turns "was that job documented?" into "open the file" — no reconstruction, no memory gaps, no missing test reports when a client disputes work months later.
- The **Registers** are what GCs/property managers ask for before adding a sub to their approved-vendor list — having them ready from day one (even solo) is a competitive edge, not busywork.
- **Standards references** mean you're not guessing at pass/fail criteria or pathway rules mid-job — but they are quick-reference only. For anything spec-critical or contractual, verify against the actual current standard (NEC free access via nfpa.org, TIA standards purchased via tiaonline.org) — cheat sheets summarize, they don't replace the source.

## Status

Full living project status (business gates, purchases, training sequence, cert bookings) is tracked in the Claude project ("Meridian Systems") — `06 Business Admin/Business Status Snapshot.md` is a local quick-reference copy, not the canonical source. Update the snapshot when Claude reconciles something new.

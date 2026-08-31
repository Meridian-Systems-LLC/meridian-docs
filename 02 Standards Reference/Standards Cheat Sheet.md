---
tags: [standards, reference]
disclaimer: Field quick-reference only, written from general trade knowledge — not a reproduction of the copyrighted standard text. Verify anything spec-critical or contractual against the actual current standard.
---

# Standards Cheat Sheet

Where to get the real documents:
- **NEC / NFPA 70** — free to read officially: create a free account at nfpa.org → Codes & Standards → List of NFPA codes & standards → NFPA 70 → "Free Access" (read-only online, always current edition).
- **TIA-568 / 569 / 606** — no legitimate free full text exists; purchase via tiaonline.org or global.ihs.com. Free practical explainers: FOA's Reference Guide to Premises Cabling (thefoa.org/tech/ref/premises/).

## TIA-568 — Cabling performance

- Governs cable/connector performance and topology for structured cabling (what category cable to use, distance limits, connector types).
- Copper distance rule of thumb: **90m permanent link (fixed cabling) + up to 10m combined patch cords = 100m channel max**, point of consolidation not exceeding this.
- Category comparison (field-practical): Cat5e (1Gb, legacy/budget), Cat6 (1Gb reliably, 10Gb short-run ~37–55m), Cat6A (10Gb full 100m, thicker/harder to pull, better for future-proofing and higher-density environments).
- T568B is the de facto default wiring pattern used by most US commercial installers (T568A is the other standard pattern — pick one and stay consistent per job/site).

## TIA-606 — Labeling & administration ("the documentation wedge")

- Governs how you identify and label everything: cables, panels, jacks, racks, spaces — so a third party can trace any connection without you present.
- This is the single most valuable standard for a solo contractor to actually apply consistently — see `Labeling Convention (TIA-606).md` for Meridian's working scheme built on these principles.
- Core idea: every cable gets a unique identifier, labeled at **both ends**, matching a record (drop schedule / as-built) that ties the identifier to a physical location and a panel port.

## TIA-569 — Pathways & spaces

- Governs conduit, cable tray, J-hooks, and equipment room/closet design: fill ratios, bend radius, separation from power, spacing of supports.
- Field rules of thumb: don't exceed conduit fill ~40% for multiple cables, respect cable manufacturer minimum bend radius (typically 4x cable OD for UTP, tighter limits apply for fiber), support horizontal cable runs at least every 4–5 ft when not in conduit/tray (J-hooks), keep cable weight off the cable itself (no strain on the jacket at supports).

## NEC (NFPA 70) — Articles that matter to Meridian's scope

- **Article 800** — Communications circuits (general rules for low-voltage comms cabling).
- **Article 770** — Optical fiber cables and raceways.
- **Article 725** — Class 2 / Class 3 remote-control, signaling, and power-limited circuits (relevant to access control, low-voltage power runs).
- **Plenum vs riser rating** — CMP (plenum-rated, required in air-handling spaces — return air plenums, above-ceiling HVAC paths) vs CMR (riser-rated, for vertical shaft runs between floors) vs CM (general purpose, most restrictive placement). Always confirm the space classification before pulling cable — wrong jacket rating in a plenum space is a code violation and a redo.

## Quick job-planning checklist pulling from all four

1. Confirm space type (plenum/riser/general) → correct cable jacket rating (NEC 800/770).
2. Plan pathway (conduit fill, bend radius, support spacing) → TIA-569.
3. Select cable category for required distance/speed → TIA-568.
4. Apply the labeling convention before the first termination, not after → TIA-606.

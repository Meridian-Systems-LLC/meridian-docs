---
tags: [standards, tia-606, labeling, differentiator]
---

# Meridian Labeling Convention

Built on TIA-606 administration principles. Applying this on every job — even a 5-drop office — is the documentation wedge: it's what lets a GC, property manager, or the client themselves trace any port in seconds instead of calling you.

## Identifier format

```
[SITE]-[SPACE]-[PANEL]-[PORT]
```

| Segment | Meaning | Example |
|---|---|---|
| SITE | Short site/client code, assigned at job intake | `RH1` (Rochester Hills, site 1) |
| SPACE | Telecom room / IDF / MDF identifier | `IDF1` |
| PANEL | Patch panel number within that space (2-digit) | `PP01` |
| PORT | Panel port number (2-digit) | `24` |

**Full label example:** `RH1-IDF1-PP01-24`

## Rules

1. **Every cable gets one identifier, labeled at both ends** — at the outlet/jack and at the panel port. Same label, both ends, no exceptions.
2. **Outlet label = panel label.** The wall jack shows the exact same identifier as the panel port it lands on. Anyone standing at either end can find the other without a drawing.
3. **Panels are numbered sequentially within a space**, left to right, top to bottom as mounted (`PP01`, `PP02`...). Don't renumber later jobs at the same site — keep the scheme consistent across visits.
4. **Color-code by function** where the client's budget allows: e.g. blue = data, white/gray = voice, red = camera/security, yellow = wireless AP. Note the scheme used on the job's Drop Schedule (see Job Template) since color conventions can vary by client preference — document what you used.
5. **Label maker, not handwriting**, for anything client-facing (per the Block 1 kit — Brady M211). Handwritten labels read as unfinished work to a GC doing a walkthrough.
6. **As-built record is mandatory**, not optional. The Drop Schedule table in the Job Template *is* the as-built — fill it live, not from memory after the job.

## Why this format specifically

- Alphanumeric, short enough to fit a small label, sorts logically in a spreadsheet or when read down a panel.
- Site code first means multi-site clients (property managers, MSPs with several locations) can be tracked in one master spreadsheet without collision.
- Space code separates buildings with multiple closets (MDF + IDF1 + IDF2) without ambiguity.

## Multi-site tracking (once past the first few jobs)

Keep a master `Site Codes.md` list (add here once you have more than 2–3 clients) mapping SITE codes to actual client/address, so codes never get reused across different clients by accident.

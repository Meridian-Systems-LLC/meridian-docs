# Week of Aug 31 — Action Plan & Business Admin Starter Kit
*Meridian Systems LLC — built Aug 30, 2026*

Block 1 kit is in hand, and the Husky 29" box + pegboard + anti-static mat + outlets gives you a real bench — that's your shop station now, not just a pile of tools in a bag. Here's what to do with it starting Monday, plus the admin layer (contracts, emails, automations, insurance, website) so the business side is as solid as the technical side.

---

## PART 1 — This Week, Day by Day

**Monday 8/31**
1. If any of the 10 Fiber U lessons are still unfinished from the weekend, close those out first — don't touch drills until that's done, it's a quick win and clears the runway.
2. Set up the bench: mount the pegboard layout (hang punch-down tool, strippers, tone probe, label maker within reach), lay down the anti-static mat where you'll handle the verifier/tester, and get the outlets wired in for the drill/label maker/soldering-adjacent gear.
3. Log every new item in the Tool Register — the Husky box itself, and every Tier-1 kit piece that arrived Sunday (serial/asset tag + condition). This is what makes an Inland Marine claim possible later and what property managers ask to see.
4. Build the practice board (2'×4' plywood, 2 keystone plates, 12-port patch panel, Cat6 spool) and mount it right at the new bench. This is the single highest-leverage thing you own right now — it's where your first-job speed comes from.
5. Start the insurance calls (see Part 3 below) — this is the one hard gate left and it's overdue to move from "quotes" to "bound."
6. Check the 8/26 outreach threads (Walbridge prequal, MFS, iTECH2/Kinettix/Telaid) — if no replies, send a one-line follow-up.

**Tuesday–Wednesday**
- Insurance: get the broker on the phone, get the crew-tier quote (see Part 3), push toward binding — COI in hand is what unlocks your first commercial site visit.
- Practice board drills: two sessions this week minimum, working toward <90 sec/termination with zero failed wiremap tests.
- Field Nation / WorkMarket: accept anything that comes in within 90 minutes. First platform orders double as paid rust-removal and your first reviews/references.

**Thursday–Friday**
- Build out the admin backbone below: proposal template, email templates, canned responses, software stack.
- Start Week 1 of the call rotation: MSPs — "Former MSP tech with cloud certs, I'm your cabling arm." Follow every call with the capabilities PDF + COI within the hour.

**Weekend 9/5–9/6**
- More practice board reps.
- CFOT prep reading (Oct 19–21 is coming).

**Confidence note:** the plan already flagged "field rust" as your main pain point starting this week, addressed by reps, and "sales confidence" as addressed structurally (Demand Engine + SOPs, not willpower). Concretely: the bench + practice board give you hands-on reps before a client ever sees you, and the platform orders give you real sites at low stakes. By the time a direct client calls, you'll have already done the motion dozens of times.

---

## PART 2 — Insurance (the one hard gate)

This is the single thing currently blocking commercial work, so it gets priority this week over admin polish.

1. **Today/Monday:** if you haven't already pulled the three online instant quotes (Next Insurance, Thimble, CoverWallet), get those done — they don't need business hours.
2. **This week:** call a Michigan commercial broker directly. Ask for a quote on the **full crew stack**, not just solo GL — Workers' Comp, $2M/$4M General Liability, and Commercial Auto — since you've flagged workers on standby beyond solo capacity. Pricing this now, before deployment, avoids a scramble later.
3. **Also ask about Inland Marine** (tools coverage) while you're on the call. The launch plan says to add it once your kit exceeds ~$3k — between the Tier-1 kit, the Husky box, and the practice board gear, you're almost certainly past that threshold now.
4. **Ask every quote the same question:** "What's your same-day COI process, and can I add clients as additional insured myself?" That responsiveness is what lets you turn around a COI same-day when a GC or property manager asks.
5. **Goal for the week:** GL bound, COI in hand. Everything downstream (Field Nation site visits, direct commercial jobs, Walbridge/MFS work) assumes this is done.

---

## PART 3 — Contracts & Proposals

You don't need a lawyer to start quoting — you need one clean template used consistently, then a single attorney pass (~$300–500) once you're about to sign your first $10k+ job or your first recurring MSA. Start with these now.

### Standard Proposal / Quote Template

```
MERIDIAN SYSTEMS LLC
[Address] · [Phone] · [Email] · [Website]

PROPOSAL FOR: [Client Name / Company]
DATE: [Date]                          VALID FOR: 30 days from date above

SCOPE OF WORK
[Plain description: e.g., "Install and terminate (12) Cat6A data drops
in accessible ceiling space, terminate both ends, test each run, and
provide a labeled port map."]

PRICING
[Line items — per-drop, mobilization minimum, materials, etc.]
Total: $[amount]

EXCLUSIONS
This proposal does not include: patching, painting, conduit installation,
permits, fire-stopping (unless listed above), or any work not explicitly
scoped above. Additional work will be quoted separately before starting.

PAYMENT TERMS
[50% deposit due before scheduling / Net-30 for established commercial
accounts — pick one]. Final payment due upon completion.

INSURANCE & DOCUMENTATION
Certificate of Insurance (COI) and W-9 available on request / attached.
Meridian Systems LLC carries General Liability insurance.

ACCEPTANCE
Signature: _______________________  Date: _______
Printed Name: ____________________
```

This mirrors what the launch plan calls out as non-negotiable: scope, exclusions, deposit terms, 30-day validity, COI + W-9 attached. Send it as a PDF every time — never a verbal quote for anything over the minimum service charge.

### Master Service Agreement (MSA) — for recurring retainer clients

Once you sell your first Managed Network Retainer or a standing overflow-labor relationship, you want a one-page MSA instead of re-quoting every month. Outline to build from (have an attorney glance at the final version before your first signature):

- Parties & effective date
- Services covered (be specific — e.g., "network layer only: VLANs, firewall basics, WiFi config, troubleshooting" — this protects your "network-layer only, never full managed IT" rule)
- Term & auto-renewal (month-to-month with 30-day written notice to cancel is standard)
- Fees & payment schedule
- Response-time expectation if you're offering one (even informal — "next business day" is fine at this stage)
- Insurance representation (you carry GL, COI on file)
- Limitation of liability
- Governing law: State of Michigan

### Tooling to make this painless
- **PandaDoc** or **DocuSign** — e-signature, and both track opens/views so you know when a client has actually looked at a proposal. Either integrates with Jobber/QuickBooks later.
- Keep one master proposal doc and one master MSA doc; never hand-edit from scratch each time.

---

## PART 4 — Client Communication (Email Templates)

Save these as Gmail templates (Settings → Advanced → Templates, or Canned Responses) so sending is one click, not a rewrite every time.

### 1. Post-call follow-up (send within the hour, every time)
```
Subject: Meridian Systems — capabilities & insurance info

Hi [Name],

Good talking today. Attached: our capabilities one-pager and Certificate
of Insurance. Quick summary — Meridian Systems is a Michigan-based
low-voltage contractor (structured cabling, network layer, fiber-capable)
serving [service area].

Happy to send a quote as soon as I have scope details, or come look at
the site directly if that's easier.

[Your name]
Meridian Systems LLC
[Phone] · [Email]
```

### 2. Cold outreach — MSP
```
Subject: Cabling arm for your overflow work

Hi [Name],

I'm [Your name] with Meridian Systems — a former MSP tech, now running
my own low-voltage/cabling contracting business in [area]. I handle the
physical layer (drops, terminations, closet cleanup, network config) so
your team can stay focused on the managed-services side.

Fully insured, COI available same-day, and I stay network-layer only —
I'm not trying to compete for your managed IT contracts, just be your
cabling arm when a client needs boots on the ground.

Worth a 10-minute call to see if there's a fit for overflow or standing
work?

[Your name] · [Phone] · [Email]
```

### 3. Cold outreach — Electrical estimator
```
Subject: Low-voltage scope on your bids

Hi [Name],

I'm [Your name], Meridian Systems — I take on the low-voltage/data
cabling scope on commercial jobs, priced per-drop, so you don't have to
carry that trade in-house or hunt for a sub last-minute.

Fully insured (COI on request), based in [area]. Would it help to have
me on your sub list for the next bid that includes a cabling scope?

[Your name] · [Phone] · [Email]
```

### 4. Quote delivery
```
Subject: Proposal — [Job/Site Name]

Hi [Name],

Attached is the proposal for [brief description]. Scope, pricing,
exclusions, and payment terms are all inside — valid 30 days.

Let me know if you'd like anything adjusted, or if you're ready to move
forward I can get this scheduled as soon as the deposit/PO is in.

[Your name]
Meridian Systems LLC
```

### 5. Post-job — review & referral ask (send same day you leave site)
```
Subject: Thanks — and a quick favor

Hi [Name],

Thanks for the work today — [one-line summary of what was done]. Photos
and the test report are attached for your records.

If you have 60 seconds, a Google review would mean a lot: [GBP review
link]. And if you know anyone else who could use cabling, network, or
camera work, I'd appreciate the introduction.

[Your name]
```

### 6. Overdue invoice
```
Subject: Invoice #[number] — following up

Hi [Name],

Just following up on invoice #[number] for $[amount], due [date]. Let me
know if you need anything from me to process payment, or if there's an
issue I should know about.

[Your name]
```

---

## PART 5 — Automations & Software Stack

Priority order — set these up roughly in this sequence, don't try to do all of it Monday:

1. **Gmail templates** for the six emails above — 15 minutes, immediate leverage every time you make a call.
2. **Google Voice auto-text on missed call:** "Thanks for calling Meridian Systems — I'll call you back within a few hours. For a faster response, email [email]." Keeps you from losing a lead to voicemail silence.
3. **Calendar recurring reminders** (do this once, forget it):
   - LLC Annual Statement — due every Feb 15
   - GL insurance renewal — set ~30 days before expiration
   - CFOT — Oct 19–21 (already booked)
   - Weekly recurring block: check Field Nation/WorkMarket + follow up on outreach threads
   - Quarterly estimated tax reminder
4. **Wave (free) or QuickBooks (~$30/mo)** — connect the Genisys business account so transactions import automatically instead of manual entry. QuickBooks is the better long-term call since every CPA and lender speaks it, and it's what you'll want by end of Year 1 anyway.
5. **Jobber or Housecall Pro** — once you're sending more than a couple quotes a week, this automates the quote → schedule → invoice → payment-reminder pipeline instead of you chasing each step manually.
6. **PandaDoc/DocuSign** — ties into #4/#5 later: signed proposal can auto-trigger an invoice.
7. **Later (once volume justifies it): Zapier or Make** — e.g., new Field Nation order → text alert; new Google review → email notification; signed contract → QuickBooks invoice created automatically. Not needed yet at solo volume, but worth knowing it's there once things get busy.

---

## PART 6 — Website Checklist

The site and Google Business Profile are already live, so this is a tune-up, not a build:

- Confirm the site states "Certificate of Insurance available on request" — commercial clients and GCs look for this explicitly.
- Link or embed the capabilities one-pager PDF directly on the site so it's not something you only send by email.
- Make sure the service list on the site matches what you're actually quoting now (Phase 1: Cat6/6A drops, MACs, closet cleanup, WiFi AP install, network setup/retainer, small camera install, sub/overflow labor) — nothing further out (fiber, access control) until CFOT and the gear are in hand.
- Contact form should route to the same email/number you're using for the templates above, so nothing falls through a separate inbox.
- Once reviews start coming in from platform work, add a reviews widget or at least a "See our reviews" link to GBP — review velocity is explicitly the Year-1 differentiator.

---

*This doc pairs with the existing project docs — the launch plan and service catalog have the full detail behind every number and rule referenced above. Treat the templates here as working drafts: fine to use starting Monday, worth one attorney pass on the MSA before your first signed retainer.*

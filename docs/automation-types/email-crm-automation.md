# Email & CRM Automation — Lead Routing, Lifecycle Flows & CRM Hygiene

> Ads bring the lead. This system decides whether that lead becomes revenue or a forgotten row in a Sheet. In Indian real estate and travel, the business that calls back first usually wins — automation is how you are first, every time.

If you have not read it yet, start with [`docs/how-automation-works.md`](../how-automation-works.md) — Trigger → Condition → Action, webhooks, idempotency, and logging all apply directly here.

---

## 1. Lead Routing — Speed-to-Lead Under 5 Minutes

### Why 5 minutes

A lead who just submitted a form is thinking about your project/destination *right now*. Every minute of delay is a minute in which a competitor — who also got enquired on the same portal or a similar ad — calls first. You do not need a study to verify this in your own business: pull your last 50 converted leads and check how many were first contacted within 5 minutes vs after an hour. Most teams find the pattern obvious in their own data.

**Target: first contact attempt within 5 minutes of form submission, 24×7 — including 9 PM on a Sunday.** No human team does that manually. Automation does the first touch; humans do the conversation.

### The standard lead flow (Trigger → Condition → Action)

> **Trigger:** New lead (webhook from Meta Lead Ads, Google Ads lead form, website form, or a portal — MISSING if a portal gives you no webhook/API; in that case use its email/Sheet export as a slower polling fallback and note the delay honestly)
> **Condition:** Phone number valid (10 digits, after cleaning country code/formatting) AND not a duplicate (see Section 3)
> **Actions, in order:**
> 1. Create/update the contact in the CRM
> 2. Assign an owner (see assignment rules below)
> 3. Send the lead an instant WhatsApp acknowledgement (template message, from your official business number) — "Thanks for your enquiry about [Project], our team will call you shortly" + one useful thing (brochure/location link) if you have it
> 4. Notify the assigned salesperson on WhatsApp with lead name, phone, project, source, and budget (whatever the form captured)
> 5. Create a follow-up task: first call attempt now; if unanswered, retries at set intervals (e.g. +30 min, +3 hrs, next morning) — set intervals that fit your team's real working pattern
> 6. Log the whole flow (timestamp, CRM ID, assignment, message status)

### Assignment rules — decide them in writing before you automate

Common models; pick one, or combine:

- **Round-robin** — leads rotate equally across the team. Fair, simple, best default for similar-capability teams.
- **Source/project-based** — luxury project leads go to senior closers; a specific project's leads go to that project's specialist.
- **Geography-based** — Gurgaon leads to the Gurgaon team, Noida leads to the Noida team.
- **Load-based** — next lead goes to whoever currently has the fewest open leads. Fairer than pure round-robin when lead quality/effort varies, but needs reliable CRM data.
- **Fallback rule (mandatory):** if the assigned person does not attempt contact within your set window, the lead escalates — notify the manager and/or reassign. An assigned-but-ignored lead is worse than an unassigned one, because everyone assumes someone else has it.

**Checklist**

- [ ] Webhook used wherever available (polling fallback documented where not)
- [ ] Phone validation + cleaning step before CRM creation
- [ ] Assignment rule written down, with a named fallback/escalation
- [ ] Instant WhatsApp acknowledgement to the lead is ON
- [ ] Salesperson notification includes everything needed to call without opening 3 tools
- [ ] Follow-up task sequence created automatically, including no-answer retries
- [ ] After-hours behaviour defined (acknowledge instantly; call task lands at next working hour — and the lead is *told* that in the message)
- [ ] Flow tested end-to-end with test leads at 3 different times of day

**Mistakes to avoid**

- Routing leads to a shared inbox/Sheet "for the team" — shared ownership = no ownership
- Instant message that promises "we will call in 5 minutes" at 11 PM when nobody will — promise only what the system actually does
- No escalation: the lead sits with one absent salesperson for 2 days
- Measuring only "lead assigned" instead of "first call attempted" — assignment is not contact

> For the real estate version of this follow-up system end to end — site-visit flows, project-wise routing, broker/portal leads — see the vertical playbook: [real-estate-automation](https://github.com/Pankajsinghbargali/real-estate-automation).

---

## 2. Deduplication — One Person, One Record

The same person enquires from your Meta ad, your website, and a portal in the same week. Without dedupe, three salespeople call them, the CRM shows three "leads", and your CPL/conversion reporting is fiction.

### Rules

- **Match key:** cleaned phone number is the primary key in India (email is secondary — people use multiple emails, rarely multiple active phone numbers for enquiries). Match on phone first, then email.
- **On match: update, don't create.** Add the new enquiry as an activity/note on the existing contact: new source, new project interest, new timestamp. The contact's history gets richer; the count stays honest.
- **Keep the original source AND the latest source.** First-touch tells you what created the customer; last-touch tells you what reactivated them. Both matter for reporting.
- **Re-enquiry = hot signal.** A duplicate is not a nuisance — a person enquiring again is usually *more* serious. Flag re-enquiries to the owner with priority, and restart the follow-up sequence.
- **Merge carefully.** Automatic merging on a weak match (similar name only) can combine two different people. Auto-merge only on exact phone match; send fuzzy matches to a human review queue.

This is idempotency in practice (see the main guide): the same lead arriving twice — via retry, via two channels — must never create a mess.

---

## 3. Enrichment — Making a Bare Lead Useful

A form often gives you only name + phone. Enrichment adds context *before* the first call. Keep it honest and consent-based:

- **From your own data (do this first):** source/campaign that produced the lead, landing page visited, project/destination enquired, any previous enquiries or site visits, preferred location/budget if captured in the form or chat.
- **From the conversation:** a short WhatsApp/chat qualifier (budget range, timeline, location preference) can enrich the record before a call — keep it to 2–3 questions max, or people drop off.
- **Third-party enrichment:** if you use an enrichment service, verify on site what data it actually provides for Indian consumer leads, its pricing, and its data-protection terms — coverage claims vary widely and are often MISSING/weak for B2C India. Never enrich with scraped personal data of unclear origin.
- **Never invent data.** An empty field is honest; a guessed budget in the CRM misleads the salesperson and the reporting.

---

## 4. Lifecycle Email Flows

Email is not the fastest channel in India — WhatsApp is — but email is where detail lives: brochures, comparisons, itineraries, price sheets, and the long nurture for people who will buy in 3–9 months (very common in real estate). Build these core flows; each email must have one job.

### Flow 1 — Welcome (immediately after enquiry/opt-in)

- Email 1 (instant): acknowledgement + what they asked for (brochure/details) + what happens next + a real contact route (phone/WhatsApp)
- Job: deliver the promised thing and set expectations. Nothing else.

### Flow 2 — Nurture (for leads not ready yet)

A spaced sequence (e.g. over 2–6 weeks — cadence you set per business) rotating value, not pressure:

- Location/project education (what is coming up in the area, connectivity, price trends in general terms)
- Social proof you are entitled to use (real delivered projects, real testimonials with permission)
- Comparison help (how to evaluate options — including honest criteria where you may not win)
- Soft check-in ("Still looking in Sector 62, or has the plan changed?") — replies to this email are gold; route them to a human fast

Rules: stop/pause the sequence the moment the lead books a visit, converts, opts out, or is in active conversation with sales. Nothing damages trust like a "Just checking in!" automated email arriving the day after a site visit.

### Flow 3 — Reactivation (cold/dormant leads, e.g. 60–180 days silent — your window)

- One honest, specific email beats five generic ones: what has changed since they enquired (new inventory, new phase, price movement you can state truthfully, new route/metro, seasonal travel window)
- One clear, low-effort CTA: reply, WhatsApp, or book a call/visit
- If no response after the defined sequence: mark dormant, stop mailing. Keeping dead weight on the list hurts deliverability for everyone else.

### Email hygiene rules for all flows

- [ ] Every flow has entry criteria, exit criteria, and a maximum number of emails — written down
- [ ] Unsubscribe/opt-out honoured immediately and everywhere (email + CRM flag synced)
- [ ] Sender is a real, monitored mailbox — replies never go to a no-reply dead end for lead flows
- [ ] Subject lines and content make no claim you cannot back (no fake discounts, no fake scarcity)
- [ ] Flow performance reviewed monthly: open/reply/conversion by email, and *unsubscribe/complaint* rates watched as health signals, not vanity metrics

**Mistakes to avoid**

- The same nurture running for a converted customer (exit criteria missing)
- Buying email lists — deliverability disaster and a consent violation; never
- Judging flows only on opens — in the WhatsApp-first Indian market, replies and downstream visits/calls are the real signals

---

## 5. CRM Hygiene Automation

CRMs decay. Within months: duplicates, stale stages, leads with no owner, no next step, and no source. Automate the housekeeping:

- **Nightly/weekly duplicate scan** — report (and auto-merge only exact phone matches; queue the rest for a human)
- **No-owner alert** — any lead/contact with no assigned owner older than X hours goes to the manager's list
- **No-next-step alert** — open leads with no future task/activity scheduled get flagged weekly; a lead without a next step is a lead being forgotten
- **Stale-stage report** — leads sitting in the same stage beyond your defined limit (per stage) surface for review — either they move, or they are honestly marked lost/dormant with a reason
- **Missing-source report** — leads with no source/campaign are listed so UTM/intake gaps get fixed at the root, not just patched
- **Lost-reason enforcement** — a lead cannot be closed as lost without selecting a reason; your future budget decisions depend on this data being real
- **Bounce/invalid cleanup** — invalid emails and wrong numbers flagged on the record so no flow keeps trying them

Principle: **automate detection and flagging freely; automate deletion almost never.** Archive and mark — do not delete history you may need for reporting or disputes.

---

## 6. Platform Notes — HubSpot & Zoho CRM

Tool capabilities and plan limits change — **verify current features and pricing on site** before committing. High-level orientation only:

### HubSpot

- **Workflows** are the automation engine: trigger-based (form submission, property change, page view) with if/then branches, delays, internal notifications, task creation, and property updates. Lead rotation/assignment actions are available depending on plan — verify on site which tier includes the automation actions you need before designing around them.
- Strong native fit if your forms, email, and landing pages also live in HubSpot — fewer connectors, fewer sync failures.
- Watch for: contact-tier pricing growth as your database grows (hygiene automation in Section 5 directly controls this cost), and automation features gated behind higher tiers.

### Zoho CRM

- **Workflow Rules** (trigger on create/edit/etc., with conditions and actions like tasks, field updates, emails, webhooks) cover most routing and hygiene needs; **Blueprint** helps enforce stage discipline for sales processes; functions/schedules (plan-dependent — verify on site) cover more custom logic.
- Common in Indian SMB/mid-size teams; pairs with the wider Zoho suite (Campaigns, Books, etc.) if you already use it.
- Watch for: webhook/API limits per plan, and keeping field naming consistent if you also sync Sheets/reporting tools.

### Either platform — the rules that matter more than the tool

- One naming convention for sources, campaigns, and stages — enforced by dropdowns, not free text, wherever the CRM allows
- Phone as the dedupe key, configured from day one
- Every automation documented in one register: name, trigger, owner, date last reviewed

---

## 7. WhatsApp Follow-Up Handoff

WhatsApp is where Indian leads actually respond. Design the handoff deliberately:

1. **Instant acknowledgement** (automated, template-based, official WhatsApp Business API route — not a personal-number bot; unofficial tools risk number bans).
2. **Salesperson alert + CRM task** created at the same moment (Section 1).
3. **Human takes over the conversation** — the moment a lead replies with a real question, a human answers. Automation's job was speed and routing, not impersonation.
4. **Structured follow-up nudges:** if the lead goes silent, a small number of pre-approved template follow-ups at sensible intervals (e.g. same evening, next day, day 3 — your cadence), each adding value (brochure, location video, price clarity) rather than repeating "Sir, any update?"
5. **Every WhatsApp outcome lands back in the CRM** — interested / visit booked / not now / wrong number — logged by the salesperson with one tap where possible, or the reporting in the next guide is fiction.
6. **Opt-out respected instantly** — a lead who says stop gets no further templates, on any channel. Flag syncs to CRM.

**Guardrails**

- Use only the official WhatsApp Business Platform/API via a recognised provider; verify provider pricing and template-approval rules on site
- Templates need approval and must match the category they are sent under — marketing templates to people who never opted in will get your number restricted
- No bulk promotional blasts to enquiry lists without clear opt-in — consent first, always

---

## Final Checklist

- [ ] Speed-to-lead measured (not assumed): median first-contact time under 5 minutes, including evenings/weekends
- [ ] Assignment rule + escalation fallback written and tested
- [ ] Dedupe on phone number active; re-enquiries flagged as priority
- [ ] Welcome, nurture, and reactivation flows each have entry/exit criteria and a human reply route
- [ ] Hygiene automations running: duplicates, no-owner, no-next-step, stale-stage, missing-source
- [ ] CRM (HubSpot/Zoho/other) automation features verified on site for your actual plan
- [ ] WhatsApp runs on the official API route, opt-outs honoured everywhere, outcomes logged back to CRM
- [ ] Weekly: a human reviews flow logs, failures, and a sample of real lead journeys end to end

*Related: Ads Automation (where the leads come from), Reporting & Dashboard Automation (how lead quality and speed show up in numbers).*

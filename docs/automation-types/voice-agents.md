# Voice Agents & Voice Automation

> Voice is the highest-trust channel in Indian marketing — and the easiest one to damage trust with. This guide covers where AI voice genuinely helps, where it must stop, and the quieter voice tools that save hours every week.

If you have not read it yet, start with [`docs/how-automation-works.md`](../how-automation-works.md) — especially "When NOT to Automate". Voice is where that section matters most.

---

## 1. AI Voice Agents — How They Work, in Simple Words

An AI voice agent is a system that can hold a spoken phone conversation. Under the hood it is a chain:

1. **Speech-to-text:** the caller's voice is transcribed to text in near real time
2. **Language model ("the brain"):** reads the transcript + a script/knowledge you gave it (project details, FAQs, qualification questions) and decides what to say next
3. **Text-to-speech:** its reply is converted back into a spoken voice
4. **Telephony layer:** the system that actually places/receives calls through a phone number/provider
5. **Logging layer:** the call recording, transcript, and extracted outcomes (interested / budget / visit booked) are pushed to your CRM

Each link in that chain can fail or sound unnatural — latency (awkward pauses), misheard words (especially names, numbers, and mixed Hindi-English speech), and flat delivery are the common tells. Modern systems handle Hinglish conversation better than older ones, but **evaluate any vendor on live calls with your own scripts and your own callers' speech patterns before committing** — a polished demo is not evidence. Vendor capabilities and pricing change fast; **verify on site**, and treat specific vendor claims in any article as MISSING until you have tested them yourself.

---

## 2. Where Voice Agents Fit in Indian Real Estate / Travel Funnels

For real estate lead follow-up flows end to end — routing, site-visit booking, and CRM discipline — pair this guide with the vertical playbook: [real-estate-automation](https://github.com/Pankajsinghbargali/real-estate-automation). This guide covers the voice layer specifically.

### Fits (with guardrails)

- **Instant first-attempt call for fresh leads, outside human hours.** A lead at 9:40 PM gets an immediate, polite call: confirm the enquiry, ask 2–3 qualification questions, offer a callback/site-visit slot, and hand the full transcript to the salesperson. Speed-to-lead is preserved; the human still owns the relationship from the next touch. (See Email & CRM Automation for the under-5-minute standard this supports.)
- **Qualification at scale for high-volume, low-ticket enquiries** — e.g. a portal-driven flood for an affordable project, or a travel enquiry campaign — where humans physically cannot attempt everyone quickly. The agent sorts: genuinely interested + qualified → human now; vague/not-now → nurture; wrong number/not interested → closed with reason.
- **Reminder and confirmation calls:** site-visit reminders the day before, document/appointment reminders, webinar reminders. Structured, low-emotion, scriptable — ideal agent work. A missed site visit costs more than the call.
- **Reactivation first-touch on old leads:** a brief, honest re-engagement call on a dormant list (with valid consent — Section 5), where responders are transferred/routed to humans immediately.
- **After-call grunt work (arguably the best use):** see Section 4 — summarising *human* calls automatically.

### Does NOT fit

- Negotiation, price discussion beyond stated facts, or any commitment ("sir, best price I can assure…") — never let an agent promise
- Complaints, angry callers, sensitive situations — detect and hand off, or schedule a human callback
- High-value luxury sales conversations where the relationship *is* the product — a luxury buyer who realises the first call was a bot starts the relationship distrusting you
- Anyone who has opted out, and any list whose consent you cannot demonstrate (Section 5)

### Qualification script design (for agent or human)

Keep it short — an agent call that interrogates will be hung up on:

1. Confirm the enquiry ("You enquired about [Project] in [Location] — is this a good minute?")
2. Purpose: self-use or investment? (real estate) / travel dates + group size (travel)
3. Budget range (offer ranges, do not demand a figure)
4. Timeline: looking to decide within…?
5. Next step offered concretely: site visit slot / detailed call with a specialist at a chosen time

Every answer is written to the CRM as structured fields, not just buried in a transcript.

---

## 3. Voice-to-Text for Your Own Work — Dictation Tools

Separate from voice *agents* (which talk to leads) are voice *input* tools (which listen to **you**). These are lower-risk, immediately useful, and underused by marketers.

**Example: Wispr Flow** (often searched as "Whisper Flow") — a dictation tool that turns your speech into cleaned-up text wherever you type. Tools like it (and OS-level dictation) are useful for:

- Dictating ad copy first drafts, briefs, and WhatsApp/email replies while walking between meetings
- Meeting notes and call notes straight after a conversation, while memory is fresh — spoken in 90 seconds instead of typed in 10 minutes
- Long CRM notes and follow-up summaries that would otherwise never get written

Practical notes:

- Dictation handles Hinglish reasonably in many tools, but proper nouns (project names, localities) get mangled — proofread names and numbers before sending anything
- **Verify pricing and platform support on site** — dictation tools differ on Windows/Mac/mobile support and free-tier limits
- Privacy check before adopting: understand where audio is processed (cloud vs on-device) per the vendor's own documentation, and do not dictate sensitive client/financial details into a tool whose data handling you have not read

The habit matters more than the tool: *speak the note immediately, edit lightly, file it in the CRM/notes system the same day.*

---

## 4. Call Recording → Summary → CRM Note Automation

This is the highest-ROI voice automation for most teams, and it involves no AI talking to customers at all:

> **Trigger:** A (human) sales call ends; the recording is available from your calling system/dialer
> **Actions:**
> 1. Recording is transcribed automatically (speech-to-text)
> 2. A summary is generated: purpose, key points, objections, budget/timeline stated, next step agreed
> 3. Structured fields are extracted: visit booked? (date/time), follow-up date, lead temperature
> 4. Summary + fields are attached to the CRM record as a note/activity; the follow-up task is created or updated
> 5. Manager gets a daily roll-up: calls made, connected, visits booked, calls with no CRM outcome logged

### Why it matters

- Salespeople hate typing notes, so notes do not get typed. This removes the excuse and the effort.
- Managers coach from real call summaries instead of guesswork.
- Reporting (see the Reporting guide) becomes real: "visit booked" comes from the call record, not from memory at Friday's review.

### Guardrails

- [ ] Transcription of Hindi/Hinglish calls is imperfect — summaries are **drafts**: the salesperson glances and corrects before the note is treated as final, especially names, numbers, and dates
- [ ] Recordings and transcripts are personal data — restrict access, define retention, and store them in your CRM/dialer system, not in personal drives and chats
- [ ] Extraction errors must fail visibly: if no next step was detected, the task is "review this call", not silence
- [ ] Call recording consent/compliance — see Section 5

---

## 5. Consent & Compliance Notes for India

*This is practical orientation, not legal advice. For calling campaigns at any scale, get your setup reviewed by a qualified Indian legal/compliance professional.*

- **Consent first.** Marketing calls should go only to people who enquired/opted in through a traceable route (form, portal, WhatsApp opt-in), and the consent record (source, timestamp) should be stored on the CRM record. Purchased/scraped calling lists are a hard no — legally risky, reputationally toxic, and they convert terribly anyway.
- **DND / TRAI framework:** India has a do-not-disturb regime for commercial communication, administered through TRAI rules and telecom operators, with separate treatment for transactional vs promotional communication and registered sender/header requirements for commercial messaging/calling at scale. The specifics of what applies to your exact setup (your entity type, calling route, and provider) must be **verified on site** with your telephony provider and against current TRAI/telecom rules — do not rely on a vendor's verbal assurance.
- **Your telephony/AI-calling provider's compliance is part of your setup:** use a recognised provider, understand which numbers/routes calls originate from, and what identification the caller sees. Verify the provider's current terms and compliance documentation on site before signing.
- **Call recording:** inform the other party that the call may be recorded, per your provider's and counsel's guidance, and apply the same rule to AI-agent calls.
- **AI disclosure:** an AI voice agent should identify itself honestly if asked, and best practice is to disclose early that it is an automated assistant. Deceiving a lead into thinking a bot is a human colleague destroys trust when discovered — and it will be discovered.
- **Data protection:** India's DPDP Act framework applies to how you collect, store, and use personal data including voice recordings and transcripts — purpose limitation, reasonable retention, and honouring withdrawal of consent/opt-outs across *all* systems (calling list, CRM, WhatsApp) are the practical takeaways. Verify current obligations on site / with counsel; rules and enforcement evolve.
- **Opt-out is instant and total:** "do not call me" on any channel ends calling, WhatsApp, and email marketing for that person — flag synced everywhere, no exceptions for "one last try".

---

## 6. Guardrails Summary

- [ ] **Human handoff always exists:** the agent can transfer to a human (in-hours) or book a human callback (after-hours) at any point — and does so immediately on request, on confusion (repeated mishearing), on emotion (anger/distress), and on any negotiation/commitment question
- [ ] **No spam calling:** no purchased lists, no cold promotional blasting, no repeated calling of non-responders beyond a small, defined attempt pattern, no calling at unreasonable hours — define your calling window (respect evenings/nights) and enforce it in the tool
- [ ] **The agent states only approved facts:** prices, offers, and availability come from a maintained knowledge source; if it does not know, it says so and offers a human — it never improvises a discount or a possession date
- [ ] **Call caps per lead:** maximum attempts and maximum agent calls per person per campaign, set in advance
- [ ] **Every call logged:** recording, transcript, structured outcome in the CRM — an unlogged agent call did not happen, and unlogged calling at scale is how compliance problems hide
- [ ] **Pilot discipline:** test on internal numbers → then a small slice of real leads with human review of *every* transcript → expand only when error and complaint rates are acceptable. Review transcripts weekly even after launch; language models and scripts drift as projects/offers change
- [ ] **Kill switch:** one named person can stop all agent calling immediately, and knows how

**Mistakes to avoid**

- Launching an agent on your full lead flow on day one because the demo sounded good
- Letting the agent "handle" price negotiation to save salesperson time
- Measuring success only on call-completion rate — measure visit bookings, complaints, opt-outs, and how often humans had to rescue calls
- Forgetting the script when the project changes — an agent quoting a sold-out phase or an old price is worse than no call

---

## Final Checklist

- [ ] Use case is in the "fits" list; human handoff, caps, and kill switch configured
- [ ] Consent records exist for every list the agent will call; opt-outs synced and honoured
- [ ] Recording disclosure + AI disclosure wording approved (with counsel/provider guidance, verified on site)
- [ ] Qualification answers land in the CRM as structured fields, with transcript attached
- [ ] Human-call recording → summary → CRM automation running, with human review of summaries
- [ ] Dictation adopted for your own notes/briefs, with names/numbers proofread
- [ ] Weekly transcript review in the calendar; script/knowledge updated whenever offers change

*Related: Email & CRM Automation (the follow-up system voice plugs into), Website & Landing Page Automation (where the consented leads originate).*

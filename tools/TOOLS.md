# The Automation Stack for Marketers — Tools Guide

*For Pankaj Singh — performance marketer since 2018 (Meta + Google Ads, luxury real estate, travel and B2B, India). Original guide written for the `automations-for-marketers` repo. Prices are only stated where the official pricing page was verified on 7 Dec 2026; everywhere else the line says "verify on site" — check before you buy, plans change often.*

**Verdict key:** **USES** = already in Pankaj's known stack · **SHOULD TRY** = worth a free-tier test for his work · **SKIP** = not the best use of money/time for his current work, with the reason.

---

## 1. Automation platforms

### n8n
The technical marketer's automation backbone. Visual workflows plus real code (JavaScript/Python in Function nodes), HTTP nodes for any API, and first-class AI-agent nodes. Best when a flow needs branching, merging, scoring or an API that no no-code tool has a connector for — exactly the five workflows in this repo's `workflows/` folder. Self-hosting keeps lead data on your own server.
Pricing (checked 7 Dec 2026): Cloud Starter €20/month billed annually (2,500 executions), Pro €50/month billed annually (10,000 executions); self-hosted Community Edition is free (you pay only for your server).
**Verdict for Pankaj: SHOULD TRY** — it is the platform all the workflows in this repo are built for; start self-hosted or on the Cloud trial.

### Make (formerly Integromat)
The friendliest visual builder of the three: scenarios are easy to read, error handling is visual, and the app library is huge. Best for form → sheet → CRM → message flows a non-developer teammate has to maintain. Less comfortable than n8n for heavy custom logic or self-hosting.
Pricing (checked 7 Dec 2026): verify on site
**Verdict for Pankaj: SHOULD TRY** — good second platform for client-side flows a team member must edit without code.

### Zapier
The largest app directory and the fastest first automation: pick a trigger, pick an action, done. Best for simple two-app hand-offs and for apps that only have a Zapier connector. Costs rise quickly because every successful action step counts as a task, and complex logic (paths, loops) gets fiddly.
Pricing (checked 7 Dec 2026): verify on site
**Verdict for Pankaj: SKIP** — n8n/Make cover his flows at lower cost per run; keep Zapier only if a client tool connects nowhere else.

---

## 2. Ads automation tools

### Meta Ads Manager (with Ads Manager rules & Advantage tools)
The native home for Meta campaigns: automated rules (pause on CPL spike, scale on ROAS), scheduled rules, and Advantage campaign budget tools. Best first layer of ads automation because it acts inside the account with no extra connector or fee. Anything cross-platform still needs n8n/Make on top.
Pricing (checked 7 Dec 2026): verify on site
**Verdict for Pankaj: USES** — already his daily driver for Meta Ads.

### Google Ads (scripts, rules & automated bidding)
Native rules, scripts and Smart Bidding do most day-to-day optimisation: budget caps, bid strategies, search-term clean-up scripts. Best paired with a sheet-based alert flow so a human approves big changes. Scripts are free to run inside the account.
Pricing (checked 7 Dec 2026): verify on site
**Verdict for Pankaj: USES** — part of his Meta + Google Ads core work; add scripts before buying any third-party optimiser.

### SEMrush
Competitor and keyword intelligence: which keywords and ads rivals run, traffic gaps, and position tracking. Best at the planning stage of a campaign and for client audits, not for day-to-day automation. Its API and reports feed nicely into a Looker Studio audit deck.
Pricing (checked 7 Dec 2026): verify on site
**Verdict for Pankaj: USES** — already in his stack for research and audits.

---

## 3. Dashboard / data tools

### Looker Studio (Google)
Free-form dashboards that clients actually open: GA4, Google Ads, Search Console and Sheets connect natively, reports refresh on a schedule and share by link. Best as the presentation layer — do the syncing in n8n/Sheets, do the storytelling here. Non-Google sources (Meta Ads especially) need a connector or a Sheet in between, which is what `central-dashboard-sync.json` in this repo does.
Pricing (checked 7 Dec 2026): verify on site
**Verdict for Pankaj: USES** — already his reporting layer; keep it, feed it cleaner Sheets.

### Supermetrics
The best-known paid connector set for Looker Studio / Sheets: pulls Meta, LinkedIn, TikTok and other non-Google data in on a schedule without code. Best when you have many client accounts and no time to maintain API pulls. The trade-off is per-source/per-destination pricing, so model the bill before rolling it to every client.
Pricing (checked 7 Dec 2026): verify on site
**Verdict for Pankaj: SHOULD TRY** — trial it on one high-volume client; use the free n8n sync in this repo everywhere else first.

### Google Sheets (as the data layer)
Not glamorous, but it is the universal joint in this stack: n8n writes to it, Looker Studio reads from it, clients understand it. Best as the staging table for ad, lead and call data before it becomes a dashboard. Keep one sheet per data type and never let two automations write to the same tab.
Pricing (checked 7 Dec 2026): verify on site
**Verdict for Pankaj: USES** — already central to his GA4 / GTM / Looker Studio workflow.

### GA4 + Google Tag Manager (GTM)
GA4 is the measurement source of truth; GTM is how events, conversions and pixels get deployed without a developer release. Together they decide whether every automation downstream is acting on true numbers. Audit the event taxonomy first — automating on broken tracking just scales the error.
Pricing (checked 7 Dec 2026): verify on site
**Verdict for Pankaj: USES** — both are core to his stack and to the dashboard sync workflow in this repo.

---

## 4. AI agent / copilot tools

### n8n AI agent nodes (built into n8n)
Agent nodes inside n8n let a workflow call a model, use tools (HTTP, sheets, CRM) and keep memory — inside the same flow that moves the lead. Best for lead scoring, ad-copy variants, and summarising call transcripts where the output must immediately update a CRM. You bring your own model API key and pay the model provider per use.
Pricing (checked 7 Dec 2026): verify on site — model API costs are separate; see n8n pricing above.
**Verdict for Pankaj: SHOULD TRY** — start with the scoring Function node pattern in `voice-agent-qualification.json`, then upgrade hot paths to an agent node.

### ChatGPT / Claude (as drafting copilots)
General AI assistants for the work around automation: ad angles, landing-page copy drafts, email sequences, and debugging a workflow expression. Best used as a drafting copilot with a human approving anything client-facing. They do not replace the automation platform — they help you build inside it faster.
Pricing (checked 7 Dec 2026): verify on site
**Verdict for Pankaj: SHOULD TRY** — use for copy and workflow debugging; keep approvals manual for client work.

### Surfer SEO
Content briefs and on-page optimisation scored against live search results. Best when a landing page or article must rank, not just convert, and it pairs well with SEMrush research. Less relevant to pure paid-media landing pages where speed and message match matter more.
Pricing (checked 7 Dec 2026): verify on site
**Verdict for Pankaj: USES** — already in his stack for SEO-led pages.

---

## 5. Voice tools

### Voice agents — for calling and qualifying leads

#### Vapi
Developer-first voice-agent platform: you choose the transcriber, model and voice, and pay per minute plus those provider costs at cost. Best when you (or your workflow) need webhooks on call end — its call-ended event is exactly what `voice-agent-qualification.json` in this repo consumes. Strong testing/simulation tools before a number goes live.
Pricing (checked 7 Dec 2026): $0.05/min Vapi hosting plus provider costs at cost; $5 free credits to start; optional Core success package $29/month. Its own calculator estimated $82–$129 for 1,000 minutes with Deepgram + OpenAI + ElevenLabs on the page checked.
**Verdict for Pankaj: SHOULD TRY** — best fit for real-estate lead qualification because the webhook + n8n path is clean.

#### Retell AI
Pay-as-you-go voice-agent platform with a more managed feel than Vapi: built-in telephony options, batch outbound calling and post-call analysis. Best for teams that want to launch outbound qualification calls without assembling the speech stack themselves. Model/voice choices still move the per-minute bill, so test with real call recordings.
Pricing (checked 7 Dec 2026): verify on site
**Verdict for Pankaj: SHOULD TRY** — try it side-by-side with Vapi on the same lead list and compare cost per qualified lead, not cost per minute.

#### Bland AI
Voice agents sold as one bundled per-minute rate covering its own model, transcription and speech (telephony separate), aimed at higher-volume and enterprise calling. Best when you want a single vendor accountable for the whole call. Less flexible if you want to swap models or voices yourself.
Pricing (checked 7 Dec 2026): verify on site
**Verdict for Pankaj: SKIP** — for now; Vapi/Retell give him cheaper, more flexible tests at his current call volumes.

### Voice-to-text — for working faster yourself

#### Wispr Flow
Dictation that types clean, formatted text into any app (Mac, Windows, iPhone, Android), plus a meeting notetaker. Best for ad copy, client updates, briefs and WhatsApp replies you would otherwise type. It learns names/jargon and keeps a personal dictionary, which helps with Indian names and property terms.
Pricing (checked 7 Dec 2026): Free plan $0 with a weekly dictation allowance; Pro $15/person/month, or $12/person/month billed annually, for unlimited dictation.
**Verdict for Pankaj: SHOULD TRY** — start on the free plan; Pro pays for itself if he dictates briefs and follow-ups daily.

#### Whisper-based transcription (e.g. OpenAI Whisper)
Speech-to-text you run through an API or locally to turn call recordings, webinars and voice notes into searchable text. Best inside automations — transcribe a call, summarise it, score the lead — rather than as a typing tool. Accuracy on mixed Hindi-English speech should be tested on his own recordings before relying on it.
Pricing (checked 7 Dec 2026): verify on site
**Verdict for Pankaj: SHOULD TRY** — use it inside n8n for call/voice-note transcripts; use Wispr Flow for live dictation.

---

## 6. Landing page / website tools

### WordPress + a fast theme / page builder
Still the workhorse for real-estate and B2B landing pages in India: full control, cheap hosting, every CRM and pixel plugs in. Best when pages must be cloned per project/campaign with UTM discipline. Keep the stack light — page speed is a Quality Score and conversion issue, not a design preference.
Pricing (checked 7 Dec 2026): verify on site
**Verdict for Pankaj: SHOULD TRY** — the default recommendation for client landing pages he controls end-to-end.

### Webflow
Cleaner, faster marketing sites with a visual CMS and strong hosting, at a higher per-site cost. Best for a polished brand/agency site rather than dozens of disposable campaign pages. Export and hosting lock-in are the trade-offs to accept knowingly.
Pricing (checked 7 Dec 2026): verify on site
**Verdict for Pankaj: SKIP** — for now; his campaign-page volume suits WordPress better, revisit for a single flagship site.

### Unbounce / Instapage (dedicated landing-page builders)
Fast A/B testing, message-match templates and built-in conversion tooling without touching the main website. Best for a single high-spend campaign where testing velocity matters. Per-page costs add up across many clients, so use sparingly.
Pricing (checked 7 Dec 2026): verify on site
**Verdict for Pankaj: SKIP** — test inside WordPress first; buy a dedicated builder only when one campaign's spend justifies it.

---

## 7. CRM automation

### HubSpot
CRM with marketing automation on one timeline: forms, email, deal pipelines, workflows and reporting that non-technical teams actually adopt. Best when a client needs marketing + sales in one place and will grow into the paid hubs. Watch seat-based pricing as the team grows — model the second year, not just the first.
Pricing (checked 7 Dec 2026): verify on site
**Verdict for Pankaj: USES** — already in his stack; use its native workflows first, n8n for cross-tool flows.

### Zoho CRM
Full CRM at India-friendly pricing, inside a wide Zoho suite (mail, books, campaigns). Best for Indian SMB and real-estate teams that need pipelines, blueprints (process automation) and telephony/WhatsApp integrations without enterprise CRM bills. Automation is capable (workflows, Blueprint, custom functions) though the UI takes more training than HubSpot.
Pricing (checked 7 Dec 2026): Free edition for up to 3 users; Standard ₹800/user/month billed annually, Professional ₹1,400, Enterprise ₹2,400, Ultimate ₹2,600 (plus GST).
**Verdict for Pankaj: USES** — already in his stack; the default CRM recommendation for his Indian SMB/real-estate clients.

### Mailchimp
Email marketing with automations (welcome, abandoned, re-engagement journeys), audiences and simple landing pages. Best for straightforward email programmes and small lists. Contact-based pricing punishes messy lists, so dedupe before importing — the lead workflow in this repo does that upstream.
Pricing (checked 7 Dec 2026): verify on site
**Verdict for Pankaj: USES** — already in his stack for email programmes.

### Klaviyo
Email + SMS built for commerce-style flows: browse/cart/post-purchase journeys and revenue attribution per flow. Best when the client sells online and email revenue must be proved flow by flow. Overkill for a pure lead-gen business with no online checkout.
Pricing (checked 7 Dec 2026): verify on site
**Verdict for Pankaj: USES** — already in his stack; keep it for commerce clients, not for real-estate lead nurture.

---

## Start free — shortlist (free tiers / free to start only)

1. **n8n (self-hosted Community Edition)** — free software; you pay only for a small server. Runs all five workflows in this repo.
2. **Zoho CRM Free edition** — free for up to 3 users (verified on its pricing page, 7 Dec 2026).
3. **Wispr Flow Free** — $0 with a weekly dictation allowance (verified on its pricing page, 7 Dec 2026).
4. **Vapi** — $5 free credits to start, then pay per minute (verified on its pricing page, 7 Dec 2026).
5. **Looker Studio + Google Sheets + GA4/GTM** — Pankaj's existing reporting layer; start with the free n8n → Sheet → Looker Studio sync in this repo before paying for connectors. *(Check current free-tier terms on site before relying on them.)*
6. **Make / Zapier free tiers** — useful for a first simple flow test; check the current free allowances on site before building on them.

Rule of thumb: prove the flow on a free tier with real leads first. Pay only when volume, reliability or a client's reporting needs force the upgrade.

---

## Sources

Official pages actually opened for this guide on 7 Dec 2026:

- Vapi pricing — https://vapi.ai/pricing
- Wispr Flow pricing — https://wisprflow.ai/pricing
- Zoho CRM pricing — https://www.zoho.com/crm/crm-for-everyone/pricing.html

The n8n figures above come from search results checked on 7 Dec 2026 that cite n8n's own pricing page as read on 5 Dec 2026 (Starter €20/month and Pro €50/month, billed annually). Pricing for every other unverified tool above is marked "verify on site" because its official pricing page was not opened and verified for this guide on 7 Dec 2026 — open the vendor's own pricing page from inside the product/vendor site before quoting or buying. Search-result summaries (for Make, Zapier, HubSpot, Retell AI, Bland AI and Supermetrics) were used only to shape the descriptions, never as the source of a quoted price.

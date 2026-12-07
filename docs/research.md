# Marketing Automation — Research

Checked: 7 December 2026. Prices are only stated where they were read on the vendor's official pricing page on that date (opened directly in this research session). Where an official page could not be opened and read directly, the entry says **verify on site** — no price is quoted from third-party reviews.

> Note on naming found during this check: several secondary sources report that Google renamed Looker Studio back to Data Studio in April 2026. Treat the product name and Pro price as verify-on-site items below.

## 1. How marketing automation actually works

A marketing automation is a saved rule that runs without a person pressing a button each time. Every useful automation has the same anatomy:

- **Trigger — what starts it.** Four common types: (1) an *event* (a form is submitted, a payment succeeds, a lead's status changes), (2) a *webhook* (another system sends an HTTP POST to a unique URL the moment something happens — this is near-instant), (3) *polling* (the automation checks an app every few minutes for new items — simpler, but slower and it is how many no-code tools work on cheaper plans), and (4) a *schedule* (every hour, every morning at 9am, every Monday).
- **Conditions and filters — whether it should run.** Example: only continue if `source = Meta Ads` AND `city = Gurgaon` AND `budget >= X`. Branching (paths / routers) sends different leads down different flows.
- **Actions — what it does, in order.** Create or update a CRM record, send a WhatsApp / email / Slack message, add a row to a sheet, pause an ad set, assign a lead to a salesperson, enrich the lead, start a nurture sequence. One trigger can fan out to many actions; one failed action should not silently kill the rest.
- **Data mapping and transformation.** Fields rarely match between systems (`phone` vs `mobile_number`, `+91...` vs `91...`). Real automations spend most of their logic on mapping, formatting dates and phone numbers, deduplicating, and setting defaults for missing values.
- **APIs — how tools talk.** Most actions are REST API calls: a method (GET/POST/PATCH), an endpoint, headers, and a JSON body. Webhooks are the reverse direction — the source system calling *your* endpoint. Rate limits are real: ad platforms and CRMs cap calls per hour, so high-volume flows need queues, batching, and back-off.
- **Auth: API keys and OAuth.** An API key is a static secret for server-to-server calls. OAuth is the "Connect your Google / Meta account" flow: the user grants scoped permission, the tool stores an access token plus a refresh token, and it refreshes the access token automatically when it expires. Token expiry / revoked access is the single most common cause of "the automation just stopped" in production. Never put keys in a sheet, a screenshot, or a public repo.
- **Scheduling and queues.** Scheduled jobs (cron-style) pull reports, sync audiences, and check budgets. Queues smooth spikes — e.g. 500 leads arriving after a webinar — so downstream APIs are not hit all at once.
- **Error handling — the part beginners skip.** A production flow needs: retries with back-off for temporary failures (network, 429 rate-limit, 5xx), a dead-letter / error log with the exact payload that failed, an alert to a human (email / Slack / WhatsApp) when retries are exhausted, idempotency (a unique key per lead/event so a retry does not create a duplicate CRM record or send two WhatsApps), and a run history you can inspect. "It worked in the test" is not the same as "it survives a token expiry at 2am."
- **Testing and safety.** Test with a dummy lead first, use sandbox / test accounts where available, add a kill switch for budget-changing automations, cap how much an automated rule can change a budget in one run, and log every change an automation makes to an ad account so it can be audited and undone by a human.

A typical performance-marketing chain: Meta Lead Ad submitted → webhook fires → lead is normalised and deduplicated → CRM record created and assigned by territory → WhatsApp greeting sent → if no reply in a set time, a reminder task is created → conversion is later sent back to Meta via Conversions API → the lead and its outcome land in a Looker Studio dashboard.

## 2. Automation platforms

### n8n

Open, node-based workflow tool that can be self-hosted or used as n8n Cloud. Workflows are built from trigger nodes and app / HTTP / code nodes, which makes it strong for API-heavy marketing work (Meta Marketing API, Google Ads, Sheets, CRMs, webhooks) and for keeping data on your own server. Because a whole workflow run counts as one execution, long multi-step flows are easier to reason about than per-action billing. Self-hosting shifts cost to your server and your maintenance.

Pricing (checked 7 Dec 2026): verify on site — the official pricing page was not opened directly in this session, so no tier price is quoted here.
Source: https://n8n.io/pricing

### Make

Visual scenario builder (formerly Integromat) with routers, filters, iterators and built-in error-handling modules. Scenarios run on a schedule or via webhook, and modules connect a large app catalogue without code. It is often the fastest way for a non-developer marketer to build a multi-branch lead-routing flow. Billing is credit-based, so AI modules and high-frequency polling need watching.

Pricing (checked 7 Dec 2026): verify on site — the official pricing page loads its plan cards dynamically and was not read directly in this session, so no tier price is quoted here.
Source: https://www.make.com/en/pricing

### Zapier

The largest app catalogue of the three and the simplest mental model: a Zap is one trigger plus one or more actions, and each successful action counts as a task drawn from one shared pool (Zaps, AI steps, MCP and SDK calls all draw from the same pool, per its pricing page). Multi-step Zaps, premium apps and webhooks are paid-plan features. Its MCP and SDK offerings let an external AI agent call Zapier's app connections, with Zapier handling authentication and token refresh.

Pricing (checked 7 Dec 2026): Free $0/month, 100 tasks, two-step Zaps; Professional from $19.99/month, 750 tasks; Team from $69/month, 2,000 tasks, 25 users; Enterprise contact for pricing. Annual vs monthly billing changes the amount — check the toggle on the page.
Source: https://zapier.com/pricing

## 3. Ads automation (platform features, no separate price)

### Meta Ads — Automated Rules and Marketing API

Inside Ads Manager, automated rules check campaigns, ad sets or ads against conditions you set and then turn them off/on, send a notification, or adjust budget or bid. That covers guardrails such as pausing a loser or alerting on overspend without any third-party tool. For anything custom — joining ad data to CRM outcomes, building campaigns from a feed, portfolio-level budget logic — the Marketing API is Meta's official programmatic route: it needs a Meta developer app, an access token with the right ad-account permissions, somewhere to host and schedule the code, and ongoing maintenance when the API changes. Start read-only, add write access last, and cap budget changes, because a buggy rule acts on live spend.

Pricing (checked 7 Dec 2026): No separate price — these are features of the ad platform itself; you pay your ad spend (and, for API work, your own hosting/development cost).
Source: Meta for Developers — Marketing API documentation (developers.facebook.com); Ads Manager automated rules in Meta Business Help Center (facebook.com/business/help)

### Google Ads — Automated Rules and Scripts

Automated rules in Google Ads make automatic account changes based on chosen settings and conditions, and can also trigger an email when a condition occurs — no code needed. Scripts go further: you paste JavaScript into the account (Tools → Bulk actions → Scripts), authorise it, preview it, and schedule it; Google's help pages describe scripts changing bids, pausing ad groups and adding keywords, and running across multiple accounts through a manager account. Changes made by a script cannot be undone, per Google's own warning, so preview and small tests come first.

Pricing (checked 7 Dec 2026): No separate price — these are features of Google Ads itself; you pay your ad spend.
Source: https://support.google.com/google-ads/answer/2472779 and https://support.google.com/google-ads/answer/188712

## 4. Dashboards and data

### Looker Studio (Google)

Google's free report builder: connect GA4, Google Ads, Search Console, YouTube, Sheets or BigQuery with Google's own connectors, build charts and tables, and share by link. It is the default starting dashboard for a performance marketer because the Google-source data is native. Its limits are practical, not visual: reports are owned by the creator's account on the free tier, scheduled email delivery is limited, and non-Google sources (Meta, LinkedIn, TikTok) need a partner connector, which is where a paid connector tool usually enters the stack.

Pricing (checked 7 Dec 2026): Free tier $0 for creators and viewers (as described in the task brief and Google's product positioning); the paid Pro tier price is verify on site — Google's official pricing page was not opened directly in this session.
Source: https://cloud.google.com/looker-studio

### Supermetrics

A connector business, not a dashboard: it pulls data from ad and marketing platforms and delivers it into Looker Studio, Google Sheets, Excel, BigQuery and other destinations on a schedule. That is what makes a single dashboard with Meta + Google + LinkedIn numbers possible without manual CSV exports. Cost depends on destinations, data sources, accounts per source and users, so the headline starting price is rarely the agency bill.

Pricing (checked 7 Dec 2026): verify on site — the official pricing page was not opened directly in this session, and secondary sources disagreed with each other on current tiers, so no price is quoted here.
Source: https://supermetrics.com/pricing

## 5. AI agents and copilots for marketing automation

This category is a layer on top of Sections 2–3, not a replacement for them. Three patterns are actually in use:

- **Builder copilots inside automation platforms** — e.g. Zapier's copilot/AI features and Make's AI assistant (Maia, described in secondary coverage as a chat assistant that drafts scenarios). They draft a workflow from a plain-language brief; a human still checks the field mapping, the filters and the budget actions before it goes live.
- **Agent access via MCP / SDK** — Zapier's pricing page (read 7 Dec 2026) describes Zapier MCP connecting an AI agent such as Claude or ChatGPT to its app catalogue so the agent can take actions, with Zapier handling authentication; MCP tool calls were listed as free through noon ET on 5 Jan 2027 on that page, after which a successful call uses 1 task. This is the safest current shape for "an AI agent that does marketing ops": scoped connections, a task meter, and a log.
- **Ad-platform agents** — Meta's and Google's own AI features (e.g. Advantage+ style campaign automation, Performance Max) automate audience, placement and budget decisions inside the ad account. They are platform features, not a separate subscription, and they still need human guardrails: exclusions, budget caps and a rule that alerts instead of silently scaling a bad day.

Pricing (checked 7 Dec 2026): No standalone price is quoted for AI copilots/agents as a category — pricing is bundled into the platform plans in Section 2 (Zapier's task pool is the verified example above) or is a platform feature in Section 3. For any specific agent product, verify on site.
Source: https://zapier.com/pricing

## 6. Voice agents and voice-to-text

### Vapi

Developer-first voice-agent orchestration: you pick the transcriber, model and voice, and Vapi runs the real-time call pipeline via API. Useful in marketing for speed-to-lead calls, qualification and appointment booking, where the agent must also fire webhooks / tool calls into a CRM mid-flow. Its pricing model is the important lesson: the headline rate is only Vapi's hosting fee, and the provider costs sit on top.

Pricing (checked 7 Dec 2026): $0.05/min Vapi hosting, pre-paid, models pass-through at cost, $5 free credits to start; its own calculator on the page estimated $82–$129 total for 1,000 minutes with Deepgram + OpenAI + ElevenLabs. Optional Core package $29/month; Pro 10% of hosting fee with a $999/month minimum; Premier custom. Add-ons on the page: HIPAA $2,000/month, extra concurrency $10/line/month, extra organisations $20/month.
Source: https://vapi.ai/pricing

### Bland AI

Voice-agent platform that takes the opposite pricing approach: one bundled per-minute rate that includes its language model, speech-to-text and text-to-speech, with no token charges or model pass-throughs. Telephony is separate — your own carrier / SIP trunk, or Bland's built-in Twilio at pass-through cost. That makes the bill easier to forecast, at the cost of less freedom to swap models.

Pricing (checked 7 Dec 2026): Start $0.14/min, $0 platform fee, $0.05/min transfer time, 10 concurrent calls, 100 calls/day; Build $0.12/min plus $299/month platform fee, $0.04/min transfer time, 50 concurrent calls, 2,000 calls/day; Enterprise custom, contracted to volume.
Source: https://www.bland.ai/pricing

### Retell AI

Pay-as-you-go voice (and chat) agent platform with no platform fee and no minimum: the per-minute price is built up from voice infrastructure plus the LLM, voice and telephony you choose, so the model choice is the biggest swing in the bill. Its page also prices the extras that surprise people later — phone numbers, extra concurrency, knowledge bases and add-ons — which is the right way to budget a calling automation.

Pricing (checked 7 Dec 2026): Voice agents $0.07–$0.31/minute pay-as-you-go (Retell Voice Infra $0.055/minute; most platform voices $0.015/minute; telephony on Retell numbers $0.015/minute); phone numbers $2.00/month; extra concurrency $8.00 per concurrency/month (first 20 free); Enterprise custom pricing.
Source: https://www.retellai.com/pricing

### Wispr Flow (voice-to-text / dictation)

Not a call agent — a dictation tool that turns speech into cleaned-up text inside other apps. In a marketing workflow it speeds up the human parts around automation: writing briefs, ad copy, CRM notes and follow-up messages. It is listed here because "voice-to-text" and "voice agent" are often confused in tool shortlists; they are different purchases.

Pricing (checked 7 Dec 2026): verify on site — the official pricing page was not opened directly in this session, so no plan price is quoted here.
Source: https://wisprflow.ai/pricing

## 7. Landing page and website automation

### Webflow

Visual website platform with a CMS, hosting, forms and (on the page read for this check) AI features and an MCP server. Marketing value is speed: a landing page can be published, form submissions can fire a webhook into a CRM / automation platform, and no developer is needed for routine edits. Note the two-bill structure — a Site plan per published site, plus a Workspace plan for the team that builds and stages sites.

Pricing (checked 7 Dec 2026): Site plans per site, billed yearly — Starter free, Basic $15/mo, Premium $25/mo; Ecommerce Standard $29/mo, Plus $74/mo, Advanced $212/mo; Workspace Core $19/mo and Growth $49/mo billed yearly; extra seats Full $39/mo and Limited $15/mo per seat billed yearly. All prices USD, plus taxes, per the page.
Source: https://webflow.com/pricing

### Framer

Design-led site builder with a CMS and hosting in one subscription, positioned for fast marketing sites and landing pages that a designer can ship without engineering. Like Webflow, the plan attaches to a site and editor seats are charged on top, so a multi-client or multi-editor setup costs more than the headline site price.

Pricing (checked 7 Dec 2026): verify on site — the official pricing page was not opened directly in this session, so no plan price is quoted here.
Source: https://framer.com/pricing

### Unbounce

Landing-page-only platform built for paid traffic: standalone pages, popups/sticky bars, A/B testing and AI traffic routing on higher tiers, with unlimited conversions and pricing metered mainly by monthly visitors. That visitor meter is the decision point — a successful campaign can push a cheap plan into overage or the next tier.

Pricing (checked 7 Dec 2026): verify on site — the official pricing page was not opened directly in this session, so no plan price is quoted here.
Source: https://unbounce.com/pricing

## 8. CRM and lead routing

### HubSpot (Marketing Hub)

CRM-first marketing automation: forms and landing pages feed a contact record, workflows score, segment and nurture it, ad audiences sync back to Meta/Google, and revenue attribution closes the loop. It replaces several point tools, which is its real selling point for a small team. Read the exact pricing page for the product you are buying — HubSpot sells several hubs and bundles, and the page opened for this check was its "for Marketers" pricing page, not a generic CRM page.

Pricing (checked 7 Dec 2026): On the page opened for this check, Marketing Hub Professional $900/mo and Enterprise $3,800/mo, prices in USD and subject to tax. Starter and Free pricing were not shown on that page, so for those tiers: verify on site.
Source: https://www.hubspot.com/pricing/marketing-plus

### Zoho CRM

Full CRM with sales pipelines, workflow rules, Blueprint process automation, territory management (which is lead routing by geography / product / vertical) and its Zia AI assistant on higher editions. For an India-based marketer it has a practical advantage: published INR pricing. Workflow automation starts well below the top editions, so most small teams should price Standard / Professional first rather than defaulting to Enterprise.

Pricing (checked 7 Dec 2026): India pricing, per user/month billed annually, taxes extra — Standard ₹800, Professional ₹1,400, Enterprise ₹2,400, Ultimate ₹2,600. The page headline also states a Free edition for up to 3 users.
Source: https://www.zoho.com/crm/crm-for-everyone/pricing.html

## What we could not verify

- n8n — tier prices and execution limits: official pricing page not opened directly in this session. Verify on site: https://n8n.io/pricing
- Make — tier prices and credit allowances (its plan cards load dynamically): verify on site: https://www.make.com/en/pricing
- Supermetrics — current tiers and starting prices: secondary sources disagreed with each other, and the official page was not opened directly. Verify on site: https://supermetrics.com/pricing
- Looker Studio Pro — the Pro per-user price, and the reported 2026 rename of Looker Studio to Data Studio: Google's official pricing page was not opened directly in this session. Verify on site: https://cloud.google.com/looker-studio
- Wispr Flow — plan prices (Free / Pro / team tiers): official pricing page not opened directly. Verify on site: https://wisprflow.ai/pricing
- Framer — site plan and editor-seat prices: official pricing page not opened directly. Verify on site: https://framer.com/pricing
- Unbounce — plan prices and visitor limits / overage: official pricing page not opened directly. Verify on site: https://unbounce.com/pricing
- HubSpot — Starter and Free tier prices for Marketing Hub, and how they differ across HubSpot's several pricing pages / bundles: only the Professional ($900/mo) and Enterprise ($3,800/mo) figures on the page cited above were read directly.
- AI agent / copilot add-ons sold separately from a platform plan (standalone agent products, per-activity agent pricing): no standalone official price was read directly in this session, so none is quoted.
- Meta Marketing API — no official pricing page exists to check because it is a platform feature; any third-party tool built on it charges its own price, which must be checked on that tool's site.

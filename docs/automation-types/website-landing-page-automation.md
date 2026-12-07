# Website & Landing Page Automation

> Your landing page is where ad money turns into leads — or evaporates. This guide covers the automation around the page: capturing every lead instantly, testing improvements, and knowing within minutes if the page breaks.

If you have not read it yet, start with [`docs/how-automation-works.md`](../how-automation-works.md) — webhooks and error handling are the backbone of everything here.

Tools are named generically in this guide. Features and pricing change constantly — **verify pricing on site** before buying anything, and treat any specific price you see in a blog post (including older ones in this space) as MISSING until you check the tool's own pricing page.

---

## 1. The Core Flow: Form → Webhook → CRM / WhatsApp

This is the single most valuable automation on most marketing websites. Everything else in this guide supports it.

### The flow, step by step

> **Trigger:** Visitor submits the form on the landing page
> **Immediate actions (seconds, automated):**
> 1. Form tool fires a **webhook** carrying the submission (name, phone, email, project/interest, page URL, UTM parameters)
> 2. Automation validates and cleans the data (phone format, required fields)
> 3. Lead is created/updated in the **CRM** (dedupe on phone — see Email & CRM Automation guide)
> 4. Lead receives an instant **WhatsApp** acknowledgement via the official WhatsApp Business route
> 5. Assigned salesperson gets a WhatsApp notification with full lead context
> 6. A backup row is written to a **Google Sheet** (your safety net and audit log)
> 7. The whole event is logged with a timestamp

### Non-negotiables

- [ ] **UTMs are captured and stored on the lead record** — campaign, source, medium, and the landing page URL. A lead without source data cannot be attributed, and unattributed leads make your ad reporting fiction.
- [ ] **Hidden fields carry context:** project name, page variant (for A/B tests, Section 3), and any pre-selected option — never make the visitor re-type what the page already knows.
- [ ] **The Sheet backup exists even if you have a CRM.** When (not if) one system fails, the Sheet is how you prove which leads arrived and recover them.
- [ ] **Failure alert:** if the webhook fails or the CRM rejects a lead, a named human is alerted immediately with the raw lead data attached — a lead must never die silently inside a failed automation. The raw submission should also be stored by the form tool itself as a second safety net; verify your form tool does this.
- [ ] **Thank-you page does double duty:** confirms submission, sets the expectation ("our team will call you within [realistic window]"), and fires the conversion event for ad platforms/GA4 — configured once, checked after every page change.
- [ ] **Test the full flow after ANY change** to the page, the form, or the automation. Submit a test lead, time it, confirm CRM + WhatsApp + Sheet + salesperson alert all fire. Page edits breaking lead flows is the most common self-inflicted wound in this entire repo.

### Form design rules that automation cannot fix later

- Ask only what sales will actually use on the first call (usually: name, phone, one qualifier). Every extra field costs conversions.
- Phone field validates Indian mobile format gently — catch typos at the form, not in the CRM.
- Consent line near the button (what they are agreeing to be contacted about) — keep the wording honest and specific.

**Mistakes to avoid**

- Form submissions going only to an email inbox ("we check it twice a day") — that is a lead graveyard, not a system
- Webhook URL changed/regenerated in the automation tool and never updated in the form — silent total lead loss; document where the URL lives
- No dedupe: the same visitor submitting twice (slow page, double tap) becomes two leads and two sales calls
- Thank-you page conversion event firing on page *load of the form page* instead of on submission — inflates platform conversions and trains ad algorithms on garbage

---

## 2. Landing Page Builders — What to Look For

Whether you use a dedicated landing page builder, your website CMS (e.g. WordPress with a page builder), a funnel tool, or a no-code website builder — judge it on automation criteria, not just design templates. **Verify pricing on site** for every tool; plans and limits change.

Selection checklist:

- [ ] **Native webhook support** (or a reliable integration with your automation tool) — this is the deal-breaker feature
- [ ] **Hidden fields + UTM capture** supported
- [ ] **Mobile editing that is truly independent** — in India, the overwhelming majority of your ad traffic is mobile; design mobile-first and treat desktop as the variant
- [ ] **Fast output:** the builder's pages should be able to pass the speed checks in Section 4 — some builders load heavy scripts that no optimisation can fix
- [ ] **Custom domain + SSL** included and straightforward
- [ ] **A/B testing** built in, or clean support for an external testing tool (Section 3)
- [ ] **Form spam protection** (captcha/honeypot) that does not destroy conversion
- [ ] **Export/exit:** if you leave the tool, can you take your pages/data? Avoid lock-in surprises

> Builder khoj mein zyada time mat lagao — the best builder is the one your team will actually use, which passes speed tests, and which webhooks reliably. (Do not over-invest time in choosing a builder; reliability and speed matter more than template beauty.)

---

## 3. A/B Testing Basics

### What it is
Show version A of a page to part of your traffic and version B to the rest, measure which produces more leads, keep the winner. Simple idea, frequently executed badly.

### Rules that keep tests honest

- **One change per test.** Headline *or* CTA *or* image — never all three. If B wins, you must know *why*, or you have learned nothing reusable.
- **Test in order of likely impact:** offer/headline promise → form length → CTA text → social proof placement → hero image. Button colour is last, not first.
- **Decide the success metric before starting:** form submissions per visitor (conversion rate) is primary; lead *quality* (from CRM outcomes) is the check that stops you optimising for junk leads.
- **Run to a real sample, not a feeling.** A test with 40 visitors proves nothing. How many you need depends on your traffic and conversion rate — use your testing tool's calculator and verify on site; as a discipline, never call a winner on a handful of conversions or on 2 days of data that include a weekend boundary.
- **Tag the variant on the lead.** The form's hidden field (Section 1) records which variant produced each lead, so weeks later you can compare variant lead *quality* in the CRM, not just quantity.
- **Document every test** in one register: hypothesis, change, dates, result, decision. Undocumented tests get re-run by the next person, wasting traffic twice.
- **Stop rules:** if a variant is catastrophically worse early (e.g. form broken — submissions near zero), kill it immediately; that is a bug, not a test result. Add a sanity check on day 1 of every test: submit a test lead through *both* variants.

**Mistakes to avoid**

- Editing a live variant mid-test ("just fixing a typo in A") — you have invalidated the comparison; restart or accept the test is void
- Testing with too little traffic for months while both variants underperform a page you could simply improve by judgement
- Declaring a winner on conversion rate while the winner's leads are visibly worse quality in the CRM

---

## 4. Page Speed Checks

Slow pages tax every rupee of ad spend: visitors leave before the form loads, and ad platforms charge you for the click either way.

### Automate the watching

- **Scheduled speed checks:** run your key landing pages through a speed testing tool (e.g. Google PageSpeed Insights / Lighthouse-based checks — verify current tool details on site) on a weekly schedule, and log the mobile score + key timings in a Sheet so trends are visible.
- **Alert on regression:** if the mobile score or load time worsens sharply after a page edit or a new script/plugin is added, alert the page owner. Speed usually dies by a hundred small additions, not one big one.
- **Test as your visitor:** mobile device profile, mid-range Android, on a typical Indian mobile network profile — not your office Wi-Fi on a flagship phone.

### The usual fixes (in impact order)

1. Compress and properly size images (the hero image is the usual culprit) — serve modern formats where the builder supports them
2. Remove unused scripts, chat widgets you no longer use, and duplicate tracking tags
3. Keep third-party tags under control via a tag manager, and audit it quarterly
4. Avoid loading a heavy video as the hero background on mobile
5. Check the *form submit* speed too — a page that loads fast but takes 8 seconds to confirm submission still loses leads

Set your own pass thresholds per page and record them; do not copy thresholds from a blog — your audience's devices and networks decide what "fast enough" means.

---

## 5. Uptime Alerts

If the landing page or the form is down, your ads are buying clicks to a dead end.

- **Uptime monitor** on every live landing page URL used in ads, checking every few minutes (interval and pricing vary by tool — verify on site), alerting on WhatsApp/email to a named person.
- **Monitor the form, not just the page:** a page can be "up" while its form/webhook is broken. Pair uptime checks with the lead-flow health check: *ads running + zero leads in X hours = alert* (this cross-check also lives in the Reporting guide — it is important enough to exist in both).
- **Monitor the domain/SSL basics:** expiry reminders for domain and certificate — an expired domain during a campaign is an unforced disaster.
- **Response playbook (write it before you need it):** alert fires → check page → if down > few minutes, pause the ads pointing to it → fix/redirect → resume → log the incident and the spend that hit the dead page.

---

## 6. Chat Widgets

- **Purpose:** catch the visitor who will chat but will not fill a form. In India, route chat to **WhatsApp** wherever possible — a click-to-WhatsApp button/widget usually outperforms a closed on-site chat box that requires an operator watching a separate dashboard.
- **Automation role:** the widget captures the click, pre-fills a sensible first message ("Hi, I want details about [Project]"), passes UTM/page context where the tool supports it, and the resulting conversation is logged/created in the CRM like any other lead (with source = chat).
- **Rules:**
  - [ ] Chat leads enter the same speed-to-lead and dedupe system as form leads — no separate shadow pipeline
  - [ ] If a bot/auto-greeting is used, it identifies itself honestly and hands off to a human fast; never let a bot attempt a full sales conversation
  - [ ] Widget must not wreck mobile speed or cover the form CTA on small screens — test on a real phone
  - [ ] After-hours: the widget sets honest expectations and captures the enquiry for morning follow-up instead of pretending someone is live

---

## 7. Personalisation Basics

Start simple; personalisation beyond this needs data discipline most teams should build first.

- **Location-aware headlines:** if the ad/UTM says the visitor came for a specific project or locality, the page headline matches it. Message match between ad and page is the cheapest conversion lift available.
- **Source-aware content blocks:** a visitor from a "price" intent campaign sees pricing information earlier; a visitor from a "location" campaign sees connectivity/map content earlier. Implement via UTM parameters + page rules in your builder/CMS (capability varies — verify on site for your tool).
- **Returning-visitor basics:** if your tool supports it, a returning visitor can be shown a shorter form (you may already have their details) or a "continue where you left off" prompt — only with proper consent handling.
- **Hard limits:** never fake personalisation (a made-up "Hi Rahul!" without data), never show different *prices* to different visitors without a clear, defensible policy, and never personalise using sensitive personal data. When unsure, show the strong generic page — a good generic page beats creepy or wrong personalisation.

---

## Final Checklist

- [ ] Form → webhook → CRM + WhatsApp + Sheet backup live, logged, and failure-alerted
- [ ] UTMs + hidden context fields stored on every lead
- [ ] Full-flow test lead passes after every page/form/automation change
- [ ] Builder chosen on webhook support, mobile quality, and speed — pricing verified on site
- [ ] A/B tests: one change, pre-set metric, variant tagged on leads, documented register
- [ ] Weekly automated speed checks logged; regression alerts on
- [ ] Uptime + lead-flow health alerts on, with a written response playbook
- [ ] Chat routes to WhatsApp, feeds the same CRM pipeline, hands off to humans
- [ ] Personalisation limited to honest message-match basics

*Related: Email & CRM Automation (what happens after the lead lands), Reporting & Dashboard Automation (landing page performance in the central dashboard).*

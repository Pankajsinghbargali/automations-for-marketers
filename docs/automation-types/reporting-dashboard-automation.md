# Reporting & Dashboard Automation — One Central Dashboard

> Stop making five reports from four platforms every Monday. Build ONE dashboard that updates itself, alert on the exceptions, and spend the saved hours on decisions.

If you have not read it yet, start with [`docs/how-automation-works.md`](../how-automation-works.md) — especially logging, scheduling/timezones, and rate limits. Reporting automation is mostly those ideas applied to numbers.

---

## 1. The Goal: One Dashboard, One Version of the Truth

The problem in most teams is not a lack of data. It is five versions of it:

- Ads Manager says 120 leads
- The CRM says 104
- The Sheet the salesperson maintains says 97
- The Monday PPT says "around 110"

Nobody is lying. Each number was pulled at a different time, with a different definition, from a different place. The fix is architectural, not motivational:

> **One central dashboard. Fixed definitions. Fixed sources. Everyone — founder, manager, salesperson — reads the same screen.**

Decide these definitions once, in writing, before building anything:

- What counts as a **lead**? (Form submitted? Valid phone? Entered in CRM?) Pick the CRM record with a valid phone as the usual ground truth for *business* reporting, and note the platform number separately.
- What is **CPL** here? Spend ÷ leads — but *which* lead count, platform or CRM? State it on the dashboard itself.
- What date does a lead belong to — submission date or CRM entry date? (They differ when sync lags.)
- What counts as a **conversion/visit/booking** and who marks it, where?

Write the definitions on the dashboard's first page. A dashboard without definitions creates arguments; a dashboard with them ends them.

---

## 2. Data Sources

A typical central marketing dashboard for an India NCR real estate / travel / B2B operation pulls from:

| Source | What it contributes | Watch out for |
|---|---|---|
| Meta Ads | Spend, impressions, clicks, platform leads, CPL | Platform leads ≠ CRM leads (sync loss, duplicates, junk) |
| Google Ads | Spend, clicks, conversions, CPA | Conversion definitions differ from GA4/CRM — do not mix silently |
| GA4 | Website sessions, landing page performance, form events | Sampling/thresholds on some reports; event naming must be consistent |
| CRM (HubSpot / Zoho / other) | Valid leads, source, stage, visits, closures, speed-to-lead | Only as good as salesperson logging discipline |
| Google Sheet (bridge/manual inputs) | Offline data: portal leads, walk-ins, closures, expenses | The usual mismatch source — control its format strictly |
| Call/WhatsApp logs (if tracked) | First-contact time, call attempts, outcomes | Often MISSING — if it is not logged, it cannot be reported; do not fake it |

Start with the sources you actually have and can keep reliable. A dashboard with 4 trustworthy sources beats one with 9 flaky ones.

---

## 3. How Data Gets In: Connectors vs API vs Sheet Bridge

Three routes, in order of preference:

### Route 1 — Native / third-party connectors (start here)
Tools that plug directly into Meta, Google Ads, and GA4 and refresh on a schedule. Lowest effort, no code.
- **Trade-offs:** cost (verify pricing on site), occasional connector outages, field limits.
- Right choice for most teams and most dashboards.

### Route 2 — Direct API pulls (when connectors fall short)
A script or automation tool (e.g. n8n / a scheduled script) calls the platform APIs, cleans the data, and writes it to a Sheet or database that the dashboard reads.
- **Trade-offs:** full control and often lower running cost, but you own the maintenance — token expiry, API changes, rate limits (see the main guide).
- Right choice when you need custom blending (e.g. spend joined to CRM stages by campaign) that connectors cannot do.

### Route 3 — The Sheet bridge (pragmatic, use with discipline)
Platform exports or automation tools write daily numbers into a structured Google Sheet; the dashboard reads the Sheet.
- **Trade-offs:** dead simple and transparent — anyone can inspect the raw numbers — but Sheets break when someone renames a tab, inserts a column, or types text into a number field.
- **Discipline rules if you use it:**
  - [ ] One tab per source, fixed column order, never renamed without telling the dashboard owner
  - [ ] Raw data tabs are append-only and edit-restricted; humans work in separate tabs
  - [ ] Dates in one format (YYYY-MM-DD), numbers as numbers, no merged cells
  - [ ] A "last updated" timestamp cell the automation writes on every run — if it is stale, everyone knows the data is stale

Many real setups are a hybrid: connectors for ads/GA4, Sheet bridge for CRM/offline data. That is fine. Document which route each source uses.

---

## 4. Looker Studio Setup Steps

Looker Studio (Google's free dashboard tool — verify current features/limits on site) is the default choice for this stack because it connects natively to Google Ads, GA4, and Sheets, and community/partner connectors exist for Meta Ads.

### Steps

1. **Sketch the dashboard on paper first.** Page 1 = the 5–7 numbers leadership checks daily (spend, leads, CPL, visits, closures, speed-to-lead). Detail pages come later. If everything is on page 1, nothing is.
2. **Connect sources one at a time** and verify each against the platform's own UI for the same date range before adding the next. Never connect all sources and debug the blend afterwards.
3. **Set the default date range deliberately** (e.g. last 30 days / this month) and make sure every chart inherits it — a single chart stuck on "last 7 days" inside a monthly dashboard is a classic silent error.
4. **Build blended views carefully** (e.g. Meta spend ÷ CRM leads by campaign). Blends join on keys — campaign names/IDs must match exactly across sources. Standardise campaign naming *in the ad accounts* first; reporting cannot fix naming chaos downstream.
5. **Add the definitions box** (Section 1) as text on page 1, plus a visible "Data last refreshed: [time]" indicator wherever your setup supports it.
6. **Scorecards with comparisons:** each headline number shows vs previous period, so "CPL ₹2,100" is instantly readable as good or bad.
7. **Filters that match how people actually ask questions:** date, project, source/campaign, location, salesperson (for CRM pages).
8. **Restrict sharing properly:** view access for the team, edit access for the owner only. A dashboard anyone can edit will eventually be edited — accidentally — before a review meeting.
9. **Test with a known day:** pick yesterday, hand-check 3 numbers against the platforms, and only then announce the dashboard as live.

**Checklist**

- [ ] Definitions written on the dashboard
- [ ] Each source verified against its platform UI before blending
- [ ] One default date range, inherited everywhere
- [ ] Campaign naming standardised at the source
- [ ] Refresh indicator / last-updated visible
- [ ] Edit access restricted; view access for the team

---

## 5. Refresh Cadence — How Fresh Is Fresh Enough?

Match freshness to the decision, not to anxiety:

- **Spend & lead counts:** daily refresh (morning, before work starts) is enough for most teams; intraday only if you run high budgets with active CPL guardrails
- **CRM stages / visits / closures:** daily; closures can be weekly if marking discipline is weekly — be honest about it on the dashboard
- **Weekly/monthly views:** refresh on the same daily run; the dashboard aggregates

Practical rules:

- Schedule refreshes in **IST** and after platforms have settled yesterday's data (early morning pulls can catch incomplete platform data — if numbers look low at 7 AM and right at 10 AM, your pull is too early, not your ads broken).
- Know each connector's refresh behaviour (verify on site for the connector you use) — "the dashboard is live" is usually false; it is "as of the last refresh", which is fine *if the timestamp is visible*.
- After any refresh failure, the dashboard must look stale (timestamp), never silently wrong.

---

## 6. Alerting — Spend & CPL Anomalies to WhatsApp / Email

A dashboard nobody opens is a poster. Alerts push the exceptions to a human.

### Alerts worth building

- **CPL anomaly:** CPL for a campaign crosses your set band vs its own recent average, with a minimum spend threshold so tiny data does not trigger it (same discipline as the Ads Automation guide)
- **Spend anomaly:** daily spend far above/below the campaign's normal pace — including **zero spend** on an active campaign
- **Lead-flow break:** platform reports leads but CRM received none/far fewer in the same window — this catches broken webhooks and expired tokens, the costliest silent failures
- **Data freshness alert:** a source has not updated by its expected time — alert the dashboard owner, not the whole team
- **Budget pacing:** month-to-date spend vs expected pace at set checkpoints

### Alert design rules

- [ ] Every alert names: what, where (campaign/project), how much, vs what baseline, and a link to the dashboard/campaign
- [ ] Urgent → WhatsApp to a named person; non-urgent → email digest. Never WhatsApp for everything — alert fatigue kills the channel within a month
- [ ] Thresholds come from each campaign's own history, reviewed monthly — not copied constants
- [ ] Every alert has an owner and an expected action. An alert nobody acts on gets deleted, not ignored
- [ ] Cap alert volume: if a rule fires daily, it is a report, not an alert — move it to the digest

---

## 7. Weekly Digest Automation

The Monday-morning (pick your day) digest replaces the manual report:

> **Trigger:** Schedule — weekly, fixed day/time IST
> **Condition:** Data freshness check passed for all sources (if not, the digest says so at the top instead of presenting stale numbers as fresh)
> **Action:** Send a summary — email and/or WhatsApp — containing:
> - Total spend, leads, CPL/CPA — this week vs last week
> - Best and worst campaigns by CPL (with minimum spend filter)
> - Funnel: leads → contacted within 5 min % → visits/bookings → closures (from CRM)
> - Top anomalies/alerts of the week and what was done about them
> - One line of data-quality status (sync gaps, missing sources — or "all sources healthy")

Rules:

- The digest **summarises and links** to the dashboard; it does not try to *be* the dashboard
- Numbers in the digest must be generated from the same sources/definitions as the dashboard — a digest built separately will eventually disagree with the dashboard, and trust in both dies
- Keep a human-written 2-line commentary slot if the team wants it — automation sends the numbers; a person adds the "why" (festival week, new launch, budget change). Label clearly which part is human.

---

## 8. Common Data-Mismatch Traps

Learn these once and you will debug 90% of "the dashboard is wrong" complaints in minutes:

1. **Attribution window differences.** Meta, Google, and GA4 count conversions over different windows and models. The same campaign will legitimately show different numbers in each. Fix: pick one source of truth per metric and write it in the definitions — never average platforms together.
2. **Timezone mismatches.** Ad account in one timezone, GA4 in another, Sheet script in a third — "yesterday" becomes three different days. Fix: standardise everything to IST (Asia/Kolkata) at the source settings, and verify.
3. **Platform leads vs CRM leads.** Duplicates, invalid numbers, sync failures, and test leads explain almost every gap. Fix: report both, track the gap itself as a health metric, and investigate when the gap widens — do not quietly pick whichever number looks better.
4. **Date of lead vs date of entry.** Backfilled CRM entries land on the wrong day/week. Fix: report on submission date where captured; note backfill days.
5. **Currency and tax.** Spend shown with/without GST or in a different currency across sources. Fix: state the convention in the definitions and convert in one place only.
6. **Renamed campaigns / restructured accounts.** History splits or vanishes in blends keyed on names. Fix: key blends on IDs where possible; keep a rename log.
7. **Manual Sheet edits.** One typed-over formula or inserted column corrupts a month. Fix: restricted raw tabs, append-only discipline (Section 3).
8. **Partial-day comparisons.** Comparing today's half-day spend against yesterday's full day. Fix: compare complete periods, or same-hours windows, and label partial data clearly.
9. **Test/junk data in production sources.** Your own test leads and the team's test submissions inflate lead counts. Fix: a test marker convention, excluded in definitions.
10. **Someone "fixed" the dashboard before a meeting.** A filter changed, a date range moved. Fix: edit access restricted; keep a change note on the dashboard.

**Mismatch debugging order:** definitions → date range → timezone → source freshness → then the data itself. It is almost never the data itself first.

---

## Final Checklist

- [ ] One dashboard, definitions written on it, one owner
- [ ] Every source verified against its platform before blending; route per source (connector/API/Sheet) documented
- [ ] Refresh scheduled in IST, timestamp visible, failures make staleness obvious
- [ ] Alerts: CPL, spend, zero-spend, lead-flow break, freshness — owned, thresholded from history, WhatsApp only for urgent
- [ ] Weekly digest auto-generated from the same sources/definitions as the dashboard
- [ ] Mismatch traps reviewed: attribution, timezone, platform-vs-CRM leads, currency, naming keys
- [ ] Monthly: a human reconciles one full week by hand against the dashboard — trust, but verify

*Related: Ads Automation (the alerts' source rules), Email & CRM Automation (the funnel data this dashboard reports on).*

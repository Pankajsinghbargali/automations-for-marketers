# Ads Automation — Meta Ads & Google Ads

> Automate the watching, alerting, and repetitive setup work around your ad accounts. Keep human judgement — and human approval — on anything that spends money.

Ads automation has the highest payoff and the highest risk of any automation in this repo. A broken lead alert costs you convenience. A broken budget rule can cost you real money overnight. So this guide is deliberately conservative: **alert first, suggest second, act automatically last — and only within tight guardrails.**

For the ad craft itself — hooks, angles, copy, and campaign structure — this guide pairs with the companion skill library: [marketing-skills-for-marketers](https://github.com/Pankajsinghbargali/marketing-skills-for-marketers). Automation runs the machine; the skills make the ads worth running.

If you have not read it yet, start with [`docs/how-automation-works.md`](../how-automation-works.md) — especially Trigger → Condition → Action, rate limits, and "When NOT to Automate".

---

## Golden Guardrails (Read First, Applies to Both Platforms)

- [ ] **Human approval before any live budget change.** No automation in this guide increases, decreases, or moves a live budget without a named human approving that specific change. Automations *propose*; humans *dispose*.
- [ ] **Test on one campaign first.** Never roll a rule or script out account-wide on day one. One campaign, low budget, watched daily for a week.
- [ ] **No real keys, tokens, or passwords anywhere.** Not in Sheets, not in scripts pasted into docs, not in screenshots, not in chat. Use each platform's official connect flow (OAuth / system users) and keep secrets in the tool's credential store only.
- [ ] **Every automated action gets logged** — what changed, when, old value, new value, and which rule/script did it.
- [ ] **Every automation has an off switch**, and the account owner knows where it is.
- [ ] **Alerts are not actions.** When in doubt, build an alert to a human instead of an automatic change. You can always upgrade an alert to an action later; recovering from a bad automatic action is harder.

---

# Part A — Meta Ads

## A1. Connecting the Ad Account Properly

Most Meta automation failures are not automation failures — they are access failures. Set this up once, correctly.

### The pieces, in simple words

- **Business Manager (Meta Business Suite / Business Settings)** — the container that owns your Pages, ad accounts, pixels/datasets, and people. Automations should connect to assets owned by the Business, not to things owned by an individual's personal profile.
- **Ad account** — the billing and campaign container. Confirm you are connecting the correct ad account ID — agencies and freelancers often have access to many, and connecting the wrong one is a classic, silent error.
- **System user** — a non-human "user" created inside Business Settings for server/API access. Unlike an employee's login, a system user does not leave the company, does not go on leave, and its access can be scoped to exactly the assets and permissions the automation needs. This is the right identity for persistent automations where the platform supports it.
- **Marketing API** — Meta's official API for ads (see "APIs in simple words" in the main guide). At a high level it is how tools read campaign performance and — with the right permissions — create or modify campaigns. You do not need to code against it directly; reputable automation/reporting tools use it on your behalf after you complete the official connect flow.

### Safe connection checklist

- [ ] Ad account, Page, and dataset/pixel are owned by the Business Manager (not a personal profile)
- [ ] You have admin-level access to the Business, and at least one other trusted person also does (never a single point of failure)
- [ ] Two-factor authentication is ON for everyone with ad account access
- [ ] The automation tool is connected via the official Meta login/approval flow — never by sharing a password
- [ ] If the tool uses a system user: it is named clearly (e.g. what it is for + date), given access only to the needed ad account(s), and its token is stored only inside the tool — never copied into a doc or Sheet
- [ ] You have noted which ad account ID is connected and verified it against Ads Manager
- [ ] You know where to revoke access (Business Settings → Integrations / Business Apps — verify exact path on site, Meta moves menus often)

**Mistakes to avoid**

- Connecting through an employee's personal login, then losing all automations the day that person leaves or changes their password
- Granting a tool full Business admin when it only needs to *read* one ad account's stats
- Connecting a test/old ad account and wondering why reports are empty
- Sharing screenshots that show tokens or app secrets — crop them out, always

## A2. Automated Rules (Inside Meta Ads Manager)

Meta's built-in automated rules are the safest place to start: they run inside Meta, need no code, and every action is visible in the account's history.

Good starter uses — **start with notifications/checks, not automatic changes:**

1. **CPL spike — notify/check first**
   - Trigger → Condition → Action framing: *If* cost per result rises well above its recent average over a meaningful window (not one bad hour) *and* spend is above a minimum threshold, *then* flag it.
   - Start as a notification rule. Only consider a pause action after the notification version has proven accurate for a few weeks — and even then, see the guardrails below.
2. **Spend pacing check** — flag campaigns that have spent a set share of budget unusually early in the day, or spent nothing at all by midday (a "zero spend" check often catches a rejected ad, an expired card, or an accidentally ended schedule before a full day is lost).
3. **Fatigue/performance check** — flag ad sets where frequency is climbing while CTR/results fall, so a human can review creative.
4. **Off-hours check for lead campaigns** — flag (do not auto-pause without thought) campaigns generating leads at hours when nobody can call them back quickly; in Indian real estate and travel, a lead called next morning is often a lead lost — sometimes the right fix is a WhatsApp auto-response, not pausing the ad.

### If you do use a pause rule, fence it tightly

- [ ] Applies to named campaigns only — never "all campaigns in account"
- [ ] Requires a minimum spend AND a minimum time window before it can fire (never judge on tiny data)
- [ ] Threshold set from that campaign's own history, not a copied number from a blog
- [ ] Notification sent to a named human every time it fires, with campaign name and reason
- [ ] A human reviews every auto-pause next working day — was it right?
- [ ] Rule reviewed monthly; stale rules deleted, not left running forever

**Mistakes to avoid**

- Judging CPL on 2 hours of data — early-morning numbers are noisy; you will pause winners
- Rules on top of rules: three rules touching the same budget will fight each other in ways nobody can debug
- Setting a rule before a festival/weekend without thinking — in India, enquiry patterns around Diwali, Eid, and long weekends are genuinely different; a "spike" may be the market, not a problem
- Forgetting a rule exists. Keep a simple register: rule name, what it does, owner, date created, date last reviewed

## A3. Bulk Publish Flow from a Sheet

When you launch many similar campaigns — e.g. multiple projects, multiple cities, or many creative variants — building each one by hand in Ads Manager is slow and error-prone. The Sheet-based flow:

### Steps

1. **Design the Sheet as the single source of truth.** One row per ad set (or per ad, if that is your structure). Columns typically: campaign name, objective, audience/location, budget (draft value), start date, landing page URL (with UTMs), creative file name/link, primary text, headline, CTA. Exact columns depend on your structure — design yours deliberately, do not copy someone else's blindly.
2. **Validate the Sheet before anything touches Meta.** Check: no blank budgets, no broken URLs, UTMs present and consistent, naming convention followed, no duplicate rows. Most bulk-publish disasters are Sheet errors, not tool errors.
3. **Generate names automatically from the row data** (project + location + audience + date) so naming stays consistent at scale.
4. **Publish as PAUSED / draft first.** The automation creates the structure; nothing spends.
5. **Human review in Ads Manager.** A person checks budgets, locations, URLs, and creatives on the actual campaigns — then activates.
6. **Log the publish:** date, who approved, Sheet version/tab used, campaign IDs created.

**Checklist**

- [ ] Sheet validated (budgets, URLs, UTMs, duplicates)
- [ ] Naming convention auto-generated, not hand-typed per row
- [ ] Publish target is PAUSED/draft — never live
- [ ] Human review + explicit approval before activation
- [ ] Publish logged with Sheet version and resulting campaign IDs

**Mistakes to avoid**

- Publishing straight to ACTIVE from a Sheet nobody re-checked
- Editing the Sheet *while* a publish is running
- One shared Sheet where anyone can change a budget cell with no trace of who did it — restrict edit access, use a separate "approved" tab as the publish source

## A4. Alerts (Meta)

Build these before any automatic action:

- **Daily morning digest:** yesterday's spend, leads, CPL per active campaign — to WhatsApp or email
- **CPL anomaly alert:** CPL above your set band vs its own recent average, with minimum spend threshold
- **Zero-spend alert:** active campaign, no spend by a set time of day
- **Balance/payment alert:** route account/payment failure notices to a human immediately — a failed card silently stops everything
- **Lead-flow alert:** leads are coming in Ads Manager but not arriving in the CRM (cross-check counts daily — see the Reporting guide)

---

# Part B — Google Ads

## B1. Connecting the Account via MCC

- An **MCC (Manager Account)** sits above one or more Google Ads accounts and is the normal way agencies and in-house teams manage access centrally. Automations, scripts, and reporting tools are typically authorised at the MCC level or on the specific child account — know which one you granted, and grant the narrower one that still does the job.
- Connect tools via the official Google sign-in (OAuth) flow with an account that has the appropriate access to the MCC/account. Never share passwords; never use a personal Gmail that nobody else can recover.
- Confirm the correct customer ID of the account you intend to automate. Like Meta account IDs, a wrong-ID connection fails silently with empty data.

**Checklist**

- [ ] Access granted at the right level (specific account preferred over whole MCC, unless the job truly spans accounts)
- [ ] Correct customer ID verified against the Google Ads interface
- [ ] The connecting Google account is a recoverable work account with 2FA on
- [ ] Access reviewed when team members change

## B2. Automated Rules (Inside Google Ads)

Google Ads has built-in automated rules for common checks and changes. Same philosophy as Meta: **notifications first.**

Good starter uses:

- **Notify** when a campaign's cost or conversions move outside a band you set, over a sensible window with minimum data
- **Notify** on disapproved ads — a disapproval caught in an hour beats one caught in a weekly review
- **Notify** when an account/campaign spends nothing during its scheduled hours
- Pause/enable for genuinely date-bound promotions (e.g. a sale that ends on a fixed date) — this is the one automatic change that is usually safe, because the date is not a judgement call. Still: log it, notify a human, and test it once.

**Mistakes to avoid**

- Rules based on same-day partial data
- Email rules sending to an inbox nobody reads — route alerts where a human actually looks (WhatsApp for urgent, email for digests)
- Leaving rules running after the campaign strategy has changed

## B3. Google Ads Scripts — What They Are, and Safe Starter Uses

**What they are:** Google Ads scripts are small pieces of JavaScript that run *inside* your Google Ads account (or MCC), on a schedule you set, using Google's own authorised access — no external keys to manage. They can read account data and, if written to, make changes. Google provides the environment, the schedule, and logs.

Because they can change live accounts, treat scripts like rules with more power: **preview first, one account/campaign first, log everything.**

Key safety features to always use:

- **Preview mode** — scripts can be run in preview to see what they *would* do without doing it. Never skip preview on a new script.
- **Logs** — read the script's logs after every early run.
- Start from scripts published by reputable sources, read them (or have someone technical read them) before running — never paste an unknown script into a live account. A script is code with your account's permissions.

### Safe starter uses (read/report/alert, not spend)

1. **Account health digest** — a scheduled script that emails you a summary: spend, conversions, cost per conversion per campaign vs the previous period.
2. **Broken-link checker** — checks that ad landing page URLs return a working page, and alerts you if any final URL is dead. A 404 landing page burns budget silently; this is one of the highest-value, lowest-risk scripts.
3. **Disapproved-ad / zero-impression alerter** — flags ads that are disapproved or campaigns serving nothing.
4. **Budget pacing reporter** — reports (does not change) how much of the monthly budget is consumed vs how much of the month has passed, so a human decides.
5. **Search terms summary** — pulls a periodic search-terms summary for human review, instead of someone manually exporting it.

**Explicitly not starter uses:** scripts that change bids or budgets on live campaigns. Those come later, if ever, with preview runs, tight caps, one campaign, and the golden guardrails at the top of this guide.

## B4. Alerts (Google)

- Daily/weekly performance digest per account (spend, conversions, CPA vs target)
- Disapproved ads alert
- Landing page down / 404 alert (via script or uptime check — see the Website guide)
- Zero-spend during scheduled hours alert
- Monthly budget pacing alert at set consumption points (e.g. 50% / 80% of budget — thresholds you set for your account)

---

## Combined Daily Routine (What Good Looks Like)

- **Morning:** one digest covering both platforms — spend, leads/conversions, CPL/CPA, anomalies flagged. A human scans it in 5 minutes.
- **During the day:** only true alerts interrupt (CPL spike, zero spend, payment failure, dead landing page) — everything else waits for the digest.
- **Weekly:** a human reviews every automated action taken that week (pauses, script actions) and every alert's accuracy. Rules that cried wolf get tuned or deleted.
- **Monthly:** access review, rule/script register review, threshold review against current CPL/CPA targets.

## Final Checklist

- [ ] Accounts connected via official flows, correct IDs verified, 2FA on, no passwords or real tokens in any file
- [ ] Rules/scripts inventoried in a register with owners and review dates
- [ ] Everything started as notify-only; automatic changes are few, fenced, logged, and tested on one campaign first
- [ ] No automation changes a live budget without human approval
- [ ] Alerts go to channels a named human actually reads
- [ ] Preview mode used for every new Google Ads script; unknown scripts never pasted into a live account
- [ ] Weekly human review of automated actions is in the calendar

*Related: Reporting & Dashboard Automation (for the digests), Email & CRM Automation (for what happens to the leads these ads generate).*

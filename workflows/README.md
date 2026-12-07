# n8n Workflows — Import Guide

Five import-ready n8n workflows for a performance marketer. Every file is a standard n8n export (top-level `name`, `nodes`, `connections`) and was validated as JSON before delivery.

> **⚠️ No real keys are included — in any file.** There are no real access tokens, API keys, phone numbers, ad account IDs, property IDs or sheet IDs anywhere in these workflows. Every such value is an obvious placeholder such as `YOUR_META_ACCESS_TOKEN`, `YOUR_AD_ACCOUNT_ID`, `YOUR_GOOGLE_SHEET_ID` or `https://YOUR_CRM_API_URL/...`. You must replace each placeholder with your own value / credential inside n8n after import. Never commit a filled-in copy with real keys to a public repo.

## How to import any workflow into n8n

1. Open your n8n instance.
2. Go to **Workflows → ⋯ (top-right) → Import from File** (in some versions: **Add workflow → Import from file**).
3. Select the `.json` file. The workflow opens inactive.
4. Replace every placeholder and attach your own credentials (see each workflow below).
5. Test with one safe test run, check the execution log node by node, **then** activate.

---

## 1. `ad-publish-flow.json` — Ad Publish Flow (Meta draft, PAUSED)

**What it does:** When a new row appears in a Google Sheet (or form export) with campaign details, it builds a Meta Ads campaign payload, creates the campaign via an HTTP Request node to the Meta Graph API, then posts a notification through a generic webhook node (Slack / WhatsApp-style gateway).

**Safety:** The campaign `status` is hard-coded to **`PAUSED`** in the Function node. It never creates an active campaign. Review and launch manually in Ads Manager.

**Credentials / connections you must add:**
- Google Sheets credential (your own Google account) — and replace `YOUR_GOOGLE_SHEET_ID`
- **Meta Ads access token (your own)** — as an n8n Header Auth credential named in the file as a placeholder; also replace `act_YOUR_AD_ACCOUNT_ID` in the Graph API URL
- Notification webhook URL — replace `https://YOUR_NOTIFICATION_WEBHOOK_URL` with your own Slack incoming webhook or WhatsApp-gateway webhook

## 2. `lead-to-crm-whatsapp.json` — Lead → CRM + WhatsApp

**What it does:** A Webhook trigger receives a lead-form submission → a Function node normalises email/phone and builds a dedupe key → an IF node stops duplicates → a generic HTTP node creates the contact in your CRM → an HTTP node sends a WhatsApp message → the lead is appended as a row in Google Sheets.

**Note on dedupe:** The Function node prepares the dedupe key and the IF node checks an `is_duplicate` flag. Point that check at your CRM/sheet lookup for your setup before going live — test with the same lead twice.

**Credentials / connections you must add:**
- CRM API credential (your own) — replace `https://YOUR_CRM_API_URL/contacts`
- WhatsApp API credential (your own, e.g. Meta WhatsApp Business / your BSP) — replace `https://YOUR_WHATSAPP_API_URL/messages`
- Google Sheets credential (your own) — replace `YOUR_GOOGLE_SHEET_ID`

## 3. `central-dashboard-sync.json` — Central Dashboard Sync

**What it does:** A daily Schedule trigger runs two placeholder HTTP pulls in parallel — **Meta Ads Insights** and **GA4 Report** — merges them, and appends the result to the Google Sheet that feeds your Looker Studio dashboard.

**Credentials / connections you must add:**
- **Meta Ads access token (your own)** — Header Auth credential; replace `act_YOUR_AD_ACCOUNT_ID`
- GA4 access (your own Google OAuth / service account) — replace `YOUR_GA4_PROPERTY_ID` and add the auth your GA4 Data API setup requires
- Google Sheets credential (your own) — replace `YOUR_DASHBOARD_SHEET_ID`, and connect that same sheet as the Looker Studio data source

## 4. `reporting-digest.json` — Weekly Reporting Digest

**What it does:** A weekly Schedule trigger reads a summary Google Sheet, a Function node formats the rows into a plain-text digest, then sends it two ways: an Email Send node and a generic webhook node (Slack / Teams / WhatsApp gateway).

**Credentials / connections you must add:**
- Google Sheets credential (your own) — replace `YOUR_SUMMARY_SHEET_ID`
- Email (SMTP) credential (your own) — replace `YOUR_FROM_EMAIL` and `YOUR_RECIPIENT_EMAIL`
- Digest webhook URL (your own) — replace `https://YOUR_DIGEST_WEBHOOK_URL`

## 5. `voice-agent-qualification.json` — Voice Agent Qualification

**What it does:** A Webhook trigger receives a voice-agent **call-ended** event (from Vapi, Retell, Bland or your own system) with transcript/summary fields → a Function node scores the lead with simple rules (mentions of budget / site visit / buy or book, plus call duration) and grades it Hot / Warm / Cold → an HTTP node updates the CRM → a webhook node notifies the owner.

**Credentials / connections you must add:**
- Voice-agent webhook secret / signing (your own, if your provider supports it) — configure it on the Webhook node and in your voice-agent provider, pointing the provider's call-ended webhook at this workflow's webhook URL
- CRM API credential (your own) — replace `https://YOUR_CRM_API_URL/contacts/update`
- Owner notification webhook URL (your own) — replace `https://YOUR_OWNER_NOTIFICATION_WEBHOOK_URL`

---

## After import — 5-minute checklist

- [ ] Search each file/workflow for `YOUR_` and replace every placeholder
- [ ] Attach credentials inside n8n — never paste keys into node notes or commit them to git
- [ ] Run once with test data and read the execution log
- [ ] For `ad-publish-flow.json`, confirm the created campaign is **PAUSED** in Ads Manager
- [ ] Only then activate the workflow

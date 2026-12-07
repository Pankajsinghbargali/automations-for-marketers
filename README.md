# ⚡ Automations for Marketers

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) ![n8n Workflows](https://img.shields.io/badge/n8n_Workflows-5-orange)

**The complete automation knowledge hub for marketers — ads, leads, dashboards, social, email, voice and AI, explained simply and built to use.**

Most marketers lose hours every week to work a machine should do: copying leads from a form into a CRM, screenshotting ad numbers for a report, chasing a follow-up that should have gone out on its own. This repo is the full map of how to hand that work over, safely, one workflow at a time.

Built by **Pankaj Singh** — Performance & Growth Marketer since 2018 (Meta & Google Ads, luxury real estate, travel & B2B), Founder, Bargali AI.

## 🧠 Automation, in one line

An automation is just this:

**Trigger → Condition → Action**

- **Trigger** — something happens. A lead fills a form. A clock hits 9 AM. A call ends.
- **Condition** — a check runs. Is this lead new? Is CPL above the limit?
- **Action** — the system does the next step. Create the CRM contact. Send the WhatsApp. Pause the ad set. Alert you.

Under the hood it is all **webhooks** (one app telling another "this just happened"), **APIs** (apps talking to each other in a fixed format) and **OAuth** (you clicking "Connect account" so tools talk with your permission, never with your password). New to all of this? Start with [How automation works](docs/how-automation-works.md) — written so a beginner gets it in one read.

## 👥 Who this is for

- Performance marketers who run Meta and Google Ads and drown in manual reporting
- Real estate, travel and B2B teams whose leads die because follow-up was slow
- Solo marketers and small teams who want a system, not more hours
- Anyone who has opened n8n, Make or Zapier, got scared, and closed the tab

## 📦 What's inside

| Folder | What you get |
|---|---|
| [docs/how-automation-works.md](docs/how-automation-works.md) | The full foundations: triggers, webhooks, APIs, OAuth, scheduling, errors, monitoring |
| [docs/automation-types/](docs/automation-types/) | Deep guides per type: ads, social, email & CRM, reporting & dashboards, websites & landing pages, voice agents |
| [docs/research.md](docs/research.md) | How the big tools actually work, with sources and pricing checked on 7 Dec 2026 |
| [tools/TOOLS.md](tools/TOOLS.md) | The full stack guide: platforms, ads tools, dashboards, AI, voice, landing pages — with verdicts and a start-free shortlist |
| [workflows/](workflows/) | Import-ready n8n workflows: ad publish flow, lead → CRM → WhatsApp, dashboard data sync, reporting digest, voice-agent handoff |
| [skills/](skills/) | Muse skills that run this system: automation-for-marketers, ads-automation, dashboard-automation, voice-agents-for-marketers |

## 🚀 How to start (free first)

1. Read [How automation works](docs/how-automation-works.md) — 15 minutes, zero tools needed.
2. Pick ONE painful manual task. Lead follow-up and reporting are the best first wins.
3. Start on a free tier: n8n self-hosted, Make free or Zapier free, a Google Sheet as your first database, Looker Studio as your first dashboard.
4. Import a workflow from [workflows/](workflows/), connect your own accounts, and run it on test data first.
5. Only then scale: add alerts, add approval gates, add the next workflow.

## ⚠️ Honest limits

- **Platforms set the rules.** Meta and Google APIs have rate limits, review steps and permission levels. Some actions will always need a human click.
- **Automation can break accounts if misused.** Aggressive auto-posting, spammy DMs or bulk calling can get ad accounts, WhatsApp numbers and pages restricted. This repo teaches the safe side of every line.
- **Anything touching money needs an approval gate.** A workflow may draft, pause on a guardrail rule or alert you. It should never raise a live budget on its own.
- **Credentials are yours alone.** Workflows here use placeholders. Your tokens and keys go into your own n8n or tool vault, never into a file or a chat.
- **Automations fail silently if you let them.** Every workflow here ships with the habit of logging and alerting, because a dead automation is worse than none.

## 🔗 Related Repositories

These six repos are one family — one system for running marketing with AI and automation:

- 🎯 [marketing-skills-for-marketers](https://github.com/Pankajsinghbargali/marketing-skills-for-marketers) — 81 original marketing skills for AI agents, plus a verified tools guide
- 🏠 [real-estate-automation](https://github.com/Pankajsinghbargali/real-estate-automation) — WhatsApp flows, call flows, listing verification and n8n workflows for real estate
- 📱 [social-media-automation](https://github.com/Pankajsinghbargali/social-media-automation) — per-platform social playbooks, tools and workflows
- 🤖 [ai-in-marketing](https://github.com/Pankajsinghbargali/ai-in-marketing) — models, costs, APIs, local AI, ready prompts and skills for using AI in marketing
- 🧭 [marketing-ecosystem](https://github.com/Pankajsinghbargali/marketing-ecosystem) — the hub that routes every marketing task to the right repo, skill and tool

This repo is the automation brain of the family. The others hold the skills and the vertical playbooks.

<p align="center">
  <img src="https://media.giphy.com/media/1xVhhfrZNVv2AEaYF6/200w.gif" width="220" alt="Celebration — huge shoutout to my brothers"/>
</p>

> 🙌 Huge Shoutout to My Brothers — [Bharat Singh](https://github.com/imbharat420) & [Techh Jork](https://github.com/techhjork) — the tech brains behind the scenes who patiently explain every tech bit to me and helped make all of this happen. Go follow them! ⭐

---

## ⭐ Make it yours

- ⭐ **Star this repo** if it saved you an hour of manual work
- 🔔 **Follow [@Pankajsinghbargali](https://github.com/Pankajsinghbargali)** for new workflows as they land
- 🤖 **[Bargali AI](https://bargali.ai.studio)** — my performance marketing & growth studio
- 📸 **Instagram [@pankajsinghbargali](https://instagram.com/pankajsinghbargali)**

## 📄 License

MIT — see [LICENSE](LICENSE). Use the workflows, learn from the guides, build your own system.

---

*Built by Pankaj Singh — Performance & Growth Marketer since 2018 | Founder, Bargali AI*

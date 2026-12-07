# Dashboard Automation

## Choose one central dashboard

- Pick one dashboard as your single source of truth and stop maintaining parallel reports

- List your sources before you build and include Meta Ads and Google Ads and GA4 and your CRM

- Put CPL and lead count and spend and site visits at the top because those drive your daily decisions

- Design the first screen for your phone so you can check numbers anywhere

- Add filters for campaign and project and date so real estate funnels stay easy to compare

## Build the Sheet bridge

- Land raw data from each source into its own tab in one Google Sheet

- Clean and standardise dates and campaign names and project names in the Sheet before reporting

- Connect the Sheet to Looker Studio and build charts only from the cleaned tabs

- Keep formulas live and check them after every change you make

- Protect raw tabs from manual edits so your numbers stay trustworthy

## Set the refresh cadence

- Refresh ad spend and lead data daily and review deeper GA4 and CRM views weekly

- Note the last updated time on the dashboard itself so you never trust stale numbers

- Run a fixed morning check at the same time each day and act on what moved

- Fix a failed refresh the same day instead of letting gaps build up

## Add anomaly alerts and digests

- Set alert thresholds for CPL spikes and spend jumps and zero lead days

- Send anomaly alerts to WhatsApp or email with the campaign and the change and the likely cause to check

- Send yourself a weekly digest with spend and leads and CPL and the best and worst campaigns

- Keep alerts few and meaningful so you never start ignoring them

## Check for data mismatches

- Compare dashboard lead counts against your CRM every week and investigate any gap

- Match spend totals back to Ads Manager before you share numbers with a client or a manager

- Watch for duplicate leads and test leads and count them the same way every time

- Document how each metric is defined so anyone reading the dashboard reads it the same way

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

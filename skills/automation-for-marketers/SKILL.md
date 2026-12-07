# Automation for Marketers

## Map the process first

- Map your current process on paper before you build anything in a tool

- Write down every step from the trigger to the final output in the order it really happens

- Mark the steps where a lead or a rupee or a live campaign can be lost if something fails

- Cut steps that add no value before you automate the rest

- Pick one small process with a clear payoff for your first build

## Pick the trigger and the tools

- Choose one clear trigger such as a new lead form submit or a new row in a Sheet or a set time each day

- Compare n8n and Make and Zapier on the connectors you actually need and the free tier you can start on

- Prefer tools you already use such as Google Sheets and HubSpot and Zoho CRM before you add a new platform

- Start free and small and prove the flow works before you pay or scale it

- Keep the tool count low so you can debug the flow on your own

## Add approval gates and safeguards

- Add a human approval gate before anything that touches budgets or live ads or client facing messages

- Send yourself a preview on WhatsApp or email and approve it before the flow acts

- Set a hard stop so the flow pauses when a value looks wrong or missing

- Test the flow with dummy leads before you connect real estate lead funnels to it

- Keep a manual way to do the same job so work never stops when a tool goes down

## Handle errors and credentials

- Add an error step that alerts you right away when a run fails

- Log every run with the time and the input and the output so you can trace a missing lead

- Check your active automations weekly and fix silent failures before they cost you enquiries

- Store every key and token in the tool credential vault and never paste a real key into a file or a chat

- Rotate a credential at once if you suspect it was shared or exposed

## Document each automation

- Write a short note for each automation covering what it does and what triggers it and where it sends data

- Browse the wider skill library at https://github.com/Pankajsinghbargali/marketing-skills-for-marketers when you want a matching marketing skill to pair with an automation

- Record the owner and the date you last tested it in that same note

- Update the note whenever you change a step or a tool or a threshold

- Review your automation list monthly and delete flows you no longer use

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

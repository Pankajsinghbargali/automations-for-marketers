# Ads Automation

## Connect accounts safely

- Connect Meta accounts through Business Manager with your own login and the least access the task needs

- Connect Google Ads through your MCC with OAuth and confirm the right customer account before you run anything

- Check the account name and currency and timezone out loud before you trust any data the flow returns

- Store tokens in the tool credential vault and never paste a real key into a file or a chat

- Remove access for tools and people you no longer use

## Set CPL and budget guardrails

- Define your target CPL for each campaign type before you write any rule

- Build automated rules that flag campaigns spending above your CPL ceiling with no leads

- Add a daily spend check that alerts you when a campaign burns budget faster than planned

- Pause only with a rule you have tested and keep the first version in alert only mode

- Review rule hits every morning before you act on them

## Publish in bulk as paused drafts

- Pull ad copy and campaign craft guidance from the companion library at https://github.com/Pankajsinghbargali/marketing-skills-for-marketers before you build new drafts

- Build your campaign structure in a Google Sheet with one row per ad and every field filled in

- Validate the Sheet for missing links and wrong locations and duplicate rows before you publish

- Push the Sheet to Meta or Google as paused drafts only

- Review every draft inside Ads Manager before you switch anything on

- Keep the source Sheet as your record of what you intended to launch

## Design alerts and approvals

- Send alerts to WhatsApp or email with the campaign name and the spend and the CPL and the action you suggest

- Require your explicit approval before any live budget change or pause or launch

- Group routine alerts into one morning digest so urgent alerts still stand out

- Act on a critical CPL or spend alert the same day you receive it

## Keep rollback habits

- Duplicate a winning campaign before you change it so you can return to the original

- Note every automated change with the date and the reason in a simple log

- Revert a change at once when CPL worsens after it and investigate before you try again

- Compare performance before and after each change over the same number of days

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

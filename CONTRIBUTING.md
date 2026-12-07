# Contributing to Automations for Marketers

Thanks for your interest in improving this repository. It is maintained by **Pankaj Singh** (Performance & Growth Marketer since 2018, Founder, Bargali AI) and built from real campaign work — contributions that keep it practical are welcome.

## What this repo contains

The automation knowledge hub for marketers: import-ready n8n workflows in `workflows/`, AI skills in `skills/`, guides in `docs/` and tool notes in `tools/` — covering ads, leads, dashboards, social, email, voice and AI.

## How to contribute

1. **Open an issue first** for anything bigger than a typo — use the Bug report or Feature request template so we agree on the change before you write it.
2. **Fork** the repository and create a branch from `main` (for example `fix/tools-pricing` or `add/new-skill-name`).
3. **Make your change** following the structure already used in the repo:
- Workflow changes go in `workflows/` — keep every JSON import-ready: valid JSON, no real credentials, placeholders clearly marked, and update `workflows/README.md` when a workflow changes.
- Skill changes go in `skills/` following the existing skill file structure.
- Guide changes go in `docs/`; tool notes in `tools/` need a price and a check date.
4. **Check your work** — click every link you add, re-check any price or platform fact you touch, and preview the Markdown.
5. **Open a pull request** against `main` using the PR template. One topic per PR keeps review fast.

## Style notes

- Every automation must state what it replaces, what a human still checks, and how it fails safely.
- Start simple: one workflow that saves real hours beats a diagram of twenty.
- Write in simple, direct language. Practical steps over theory.
- Never add credentials, API keys, client data or personal information.
- Prices and platform details go stale — always date-stamp what you check.

## License

By contributing, you agree that your contribution is released under the MIT License of this repository.

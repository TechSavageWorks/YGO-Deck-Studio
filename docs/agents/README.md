# Agent rules index

The detailed rules that used to live in [`AGENTS.md`](../../AGENTS.md), moved word for word on 2026-12-15 so `AGENTS.md` stays short enough for every agent to load whole (at most 16,000 characters). Nothing was deleted and these rules still apply. Before you change a feature, search this folder for the feature, file or function you are touching and read what it says.

## Adding a rule

Give a new rule the next free number (rule 1 if `rules/` does not exist yet), put its full text in `rules/` (ten rules per file: `001-010.md`, `011-020.md` ..., each rule headed by `<a id="rule-N"></a>` and `## Rule N: <title>`) and add its line under "Numbered rules" below, in the same pull request. Numbers never change or get reused. To change a moved section, edit its file here. Add a short line to `AGENTS.md` only when every change needs the rule; CI fails when `AGENTS.md` grows past 16,000 characters (`docs/REPOSITORY_STANDARDS.md` section 5).

## Sections still in AGENTS.md

- [Standing release rules](../../AGENTS.md#standing-release-rules)
- [Current baseline](../../AGENTS.md#current-baseline)
- [Repository and release feed](../../AGENTS.md#repository-and-release-feed)
- [Versioning](../../AGENTS.md#versioning)
- [Build](../../AGENTS.md#build)
- [Tests](../../AGENTS.md#tests)
- [Update architecture](../../AGENTS.md#update-architecture)
- [Data locations](../../AGENTS.md#data-locations)
- [Repository layout contract](../../AGENTS.md#repository-layout-contract)
- [Repository standards (all contributors and AI tools)](../../AGENTS.md#repository-standards-all-contributors-and-ai-tools)
- [Cloud agent handoffs](../../AGENTS.md#cloud-agent-handoffs)

## Numbered rules

None yet.

## Moved sections

- [Preservation rules](preservation-rules.md)

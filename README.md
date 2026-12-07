<div align="center">

<img src="docs/assets/logo.svg" alt="Agent Forge logo" width="120">

# Agent Forge

**Turnkey agent framework installer for Claude Code.**

Point it at any project, get a tailored multi-agent system: designed from real evidence,<br />
installed with approval gates, audited by an independent verifier.

[![Version](https://img.shields.io/badge/version-0.1.0-4493f8?style=flat-square)](.claude-plugin/plugin.json)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-d97757?style=flat-square)](.claude-plugin/marketplace.json)
[![Agents](https://img.shields.io/badge/agents-4-24292f?style=flat-square)](agents)
[![Commands](https://img.shields.io/badge/commands-3-24292f?style=flat-square)](commands)
[![License](https://img.shields.io/badge/license-all%20rights%20reserved-555?style=flat-square)](LICENSE)
[![Producer ≠ verifier](https://img.shields.io/badge/producer%20%E2%89%A0%20verifier-enforced-f4c430?style=flat-square)](docs/design-guarantees.md)

<a href="#get-started"><img alt="Get started" src="https://img.shields.io/badge/Get%20started-4493F8?style=for-the-badge" height="40"></a> <a href="docs/usage.md"><img alt="Usage" src="https://img.shields.io/badge/Usage-24292f?style=for-the-badge" height="40"></a> <a href="docs/design-guarantees.md"><img alt="Design guarantees" src="https://img.shields.io/badge/Design%20guarantees-24292f?style=for-the-badge" height="40"></a>

<br />

<img src="docs/assets/hero.svg" alt="forge-plan designs with forge-scout and forge-architect, you approve the file manifest, forge-installer writes it, forge-auditor scores it independently." width="1000" />

<sub>Three stages, four agents, one hard rule: the producer of an output never verifies it.</sub>

<img src="docs/assets/readme/screen-tree.jpg" alt="Real tree listing of this repository: plugin manifests, four agents, three commands and the framework-builder skill." width="800" />

<sub>Real output of a tree listing of this repository: the whole plugin.</sub>

</div>

## What Agent Forge does

Built for agencies and consultants who set up agent systems on client projects — repeatably, without
copy-pasting prompts.

| Piece | What it does |
|---|---|
| [`/forge-plan`](commands/forge-plan.md) | Discovery + design report, no files written |
| [`/forge-apply`](commands/forge-apply.md) | Installs exactly the approved plan |
| [`/forge-audit`](commands/forge-audit.md) | Scores any framework against the methodology |
| [`forge-scout`](agents/forge-scout.md) · [`forge-architect`](agents/forge-architect.md) | Read-only sweep; roster, contracts, file manifest |
| [`forge-installer`](agents/forge-installer.md) · [`forge-auditor`](agents/forge-auditor.md) | Writes the manifest; scores it independently |
| [`framework-builder`](skills/framework-builder/SKILL.md) | The methodology (the core spec) |

## Get started

```
/plugin marketplace add <this-repo-or-path>
/plugin install agent-forge
```

Then, in the client project:

```
/forge-plan "what the system should achieve"
/forge-apply
/forge-audit
```

Step by step: [Usage](docs/usage.md).

## Showcases

### Design before any file is written

<img src="docs/assets/readme/plan.svg" alt="forge-plan runs forge-scout and forge-architect and prints a PLAN report with a file manifest; no file is written." width="800" />

<img src="docs/assets/readme/screen-forge-plan.jpg" alt="The forge-plan command file: load framework-builder in PLAN mode, five steps, do not write or modify any files." width="800" />

<sub>The real command file `commands/forge-plan.md`.</sub>

### An independent auditor

<img src="docs/assets/readme/audit.svg" alt="Four separate agents; the auditor scores any framework and never audits its own output." width="800" />

<img src="docs/assets/readme/screen-auditor.jpg" alt="The first lines of agents/forge-auditor.md." width="800" />

<sub>The real agent definition `agents/forge-auditor.md` (first 40 lines).</sub>

## How it works

PLAN and APPLY are separate: nothing is written until a human approves the exact file manifest. Two shapes can be
installed — a subagent framework (`.claude/agents/*.md`) or a runtime framework of scheduled Markdown agents with an
orchestrator layer. Details: [What it does](docs/what-it-does.md) · [What gets installed](docs/what-gets-installed.md) ·
[Design guarantees](docs/design-guarantees.md).

## Quality

- Versions and counts come from the repository: plugin `0.1.0`, 4 agents, 3 commands, 1 skill.
- No CI and no automated tests in this repository.

## Known limitations

- The `templates/runtime/` kit named in the docs and in `skills/framework-builder/SKILL.md` is **not in this repository**, so runtime-framework installs have no kit to copy until it is added.
- `.claude-plugin/plugin.json` still has placeholder author details.
- The marketplace command needs this repository's path or URL filled in.

## Documentation

| Page | Contents |
|---|---|
| [What it does](docs/what-it-does.md) | The three-stage pipeline |
| [Install](docs/install.md) | Marketplace commands |
| [Usage](docs/usage.md) | Plan, review, apply, audit |
| [What gets installed](docs/what-gets-installed.md) | Subagent or runtime framework |
| [Design guarantees](docs/design-guarantees.md) | Evidence-first, least privilege, approval gates |
| [Repository layout](docs/repository-layout.md) | Folders |
| [License](docs/license.md) | Proprietary, all rights reserved ([LICENSE](LICENSE)) |

<div align="center">

# 📐 idea-to-blueprint

### Turn raw ideas into implementation-ready product blueprints

**An AI agent skill that conducts adaptive product interviews and generates six professionally structured planning documents — fully traceable, cross-reviewed, and milestone-gated.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Agent Skill](https://img.shields.io/badge/Type-Agent%20Skill-purple.svg)]()

---

*"Don't build the wrong thing. Blueprint it first."*

</div>

## 🎯 What It Does

**idea-to-blueprint** is a reusable agent skill that transforms a rough product idea, user request, or existing codebase into a **complete, implementation-ready product blueprint** through:

1. 🗣️ **Adaptive Interview** — Context-aware, conversational product discovery (not a questionnaire dump)
2. 🤖 **Specialist Agents** — Dedicated roles for PRD, architecture, UX, data, and planning
3. 🔍 **Cross-Document Review** — Independent consistency checks with traceability
4. 🚦 **Milestone-Gated Engineering** — Thin vertical slices with demo gates and rollback paths

## 📚 Generated Documents

| # | Document | What It Covers |
|---|----------|---------------|
| 1 | `01-PRD.md` | Requirements, acceptance criteria, success metrics, scope |
| 2 | `02-TRD.md` | Architecture, stack rationale, deployment, security, reliability |
| 3 | `03-APPFLOW-USER-JOURNEYS.md` | Personas, end-to-end journeys, flows, error recovery |
| 4 | `04-UI-UX-DESIGN-SPEC.md` | Screen inventory, interactions, design tokens, accessibility |
| 5 | `05-BACKEND-DATA-SCHEMA.md` | Entities, APIs, data lifecycle, authorization, migrations |
| 6 | `06-IMPLEMENTATION-PLAN.md` | Milestones, tasks, dependencies, estimates, release gates |

**Plus control artifacts:** Product Brief, Decision Log, Traceability Matrix, and Consistency Report.

## ⚙️ How It Works

```
+----------------------------------------------------------+
│                    idea-to-blueprint                     │
+----------------------------------------------------------│
│                                                          │
│  Gate 0  →  Intake & Context Inspection                  │
│  Gate 1  →  Adaptive End-to-End Interview                │
│  Gate 2  →  Canonical Product Brief & Decisions          │
│  Gate 3  →  Specialist Agent Authoring (6 roles)         │
│  Gate 4  →  Document Assembly                            │
│  Gate 5  →  Cross-Document Integration Review            │
│  Gate 6  →  Milestone-Gated Development Plan             │
│  Gate 7  →  Delivery & Handoff                           │
│                                                          │
+----------------------------------------------------------+
```

## 🚀 Quick Start

### 1. Install

Install into the project where you want to use the skill. With Node.js and npm installed, run:

```bash
npx --yes skills@1.13.1 add inov8ing/idea-to-blueprint-for-aiskill --skill idea-to-blueprint -a codex -a claude-code -y
```

This project-local command is verified with Skills CLI 1.13.1 and Node.js 24.24 on Linux. It installs the full skill directory under `.agents/skills/idea-to-blueprint` for Codex and links it from `.claude/skills/idea-to-blueprint` for Claude Code. It does not run the blueprint workflow. Review the skill before using it. To target only one agent, omit the other `-a` option.

Prefer manual installation? Clone the repository and copy its contents, including `SKILL.md`, `agents/`, `references/`, and `templates/`, into a directory named `idea-to-blueprint` in your agent's skill discovery folder. The repository name and skill name are different.

### 2. Use

Explicitly invoke `$idea-to-blueprint` in Codex or `/idea-to-blueprint` in Claude Code, then describe your product idea. Depending on your agent's skill discovery settings, it may also activate automatically when you:

- Share a **new product idea**
- Ask to **plan, design, or architect** a product
- Ask for a **PRD, TRD, or technical blueprint**
- Request planning for an **existing codebase**

```
"I want to build a collaborative whiteboard app for remote teams 
with real-time sync, export to PDF, and offline support."
```

The agent will inspect context, interview you in manageable batches, and produce the full blueprint.

## 🗂️ Repository Structure

```
idea-to-blueprint/
+-- SKILL.md                          # Core skill instructions (entry point)
+-- README.md                         # This file
+-- LICENSE                           # MIT License
+-- CONTRIBUTING.md                   # Contribution guidelines
+-- agents/
│   +-- README.md                     # Agent role definitions
+-- references/
│   +-- interview-playbook.md         # Interview phases & completion checklist
│   +-- agent-orchestration.md        # Specialist role assignments & scheduling
│   +-- document-contracts.md         # Six-document quality contracts
│   +-- milestone-gated-engineering.md # Delivery milestone playbook
│   +-- human-centered-quality-bar.md # Anti-slop UX quality review
+-- templates/
    +-- AGENT_COMPLETION_TRIGGER.md   # Repository-level agent rule
    +-- PRD.template.md
    +-- TRD.template.md
    +-- APPFLOW-USER-JOURNEYS.template.md
    +-- UI-UX-DESIGN-SPEC.template.md
    +-- BACKEND-DATA-SCHEMA.template.md
    +-- DECISION-LOG.template.md
    +-- IMPLEMENTATION-PLAN.template.md
```

## 🛡️ Safety Model

| Principle | Detail |
|-----------|--------|
| **Read-only by default** | Planning never modifies source code unless explicitly authorized |
| **No invented certainty** | Assumptions are labeled, not hidden as facts |
| **Preserve existing work** | Never overwrites files, resets git, or discards uncommitted changes |
| **No secrets in docs** | Credentials and sensitive config stay out of generated artifacts |
| **Honest verification** | Never claims tests, research, or agents ran unless they actually did |

## 🧩 Compatibility

This skill is **agent-agnostic** and works with any AI coding assistant that supports the skill/instruction file pattern:

- **Google Antigravity / Gemini** — Place in `~/.gemini/config/skills/`
- **Cursor** — Place in `.cursor/skills/` or equivalent
- **Claude Code / Codex** — Use the project-local install command above, or copy the full skill to `.claude/skills/idea-to-blueprint/` or `.agents/skills/idea-to-blueprint/` respectively. See [Claude Code skills](https://code.claude.com/docs/en/skills) and [Codex skills](https://developers.openai.com/codex/skills).
- **Other agents** — Follow your agent's skill loading docs

## 🤝 Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Built with ❤️ by [@inov8ing](https://github.com/inov8ing)**

*Stop guessing. Start blueprinting.*

</div>
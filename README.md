# 🌱 Calm IT Operations
### A Human-Centric IT Operations Playbook + AI Agent Skills for Sustainable, World-Class Delivery

![License](https://img.shields.io/badge/license-MIT-green) ![Status](https://img.shields.io/badge/status-active-blue)

## Why This Repository Exists
Most IT Operations knowledge is learned the hard way:
* Through burnout
* Through internal politics
* Through late-night incidents
* Through audits driven by fear, not clarity

This repository exists to offer a **calm, practical alternative**. It captures real operational practices used in universities and mid-sized organizations to run reliable services without hero culture.

It now serves two readers:
* **IT leaders and teams**, who can follow the human playbook from [`00-START-HERE`](./00-START-HERE/) to [`05-UNWRITTEN-RULES`](./05-UNWRITTEN-RULES/).
* **AI assistants** (Cursor, Claude Code, Grok Bot, and others), who can load the 13 Agent Skills in [`skills/`](./skills/).

## 📂 Repository Structure

* **[`00-START-HERE`](./00-START-HERE/)**: Onboarding for new IT Managers.
* **[`01-FOUNDATION`](./01-FOUNDATION/)**: The mindset: Stability > Speed.
* **[`02-THE-PLAYBOOK`](./02-THE-PLAYBOOK/)**: **(Start Here)** Practical templates (Excel) & guides.
* **[`03-TEAM-CULTURE`](./03-TEAM-CULTURE/)**: Hiring & preventing burnout.
* **[`04-GOVERNANCE-AUDIT`](./04-GOVERNANCE-AUDIT/)**: ISO 27001 & Audit readiness.
* **[`05-UNWRITTEN-RULES`](./05-UNWRITTEN-RULES/)**: Managing politics and saying "No".
* **[`skills/`](./skills/)**: 13 ready-to-use AI Agent Skills (`SKILL.md` playbooks).

## 🚀 How to Use
1.  **Fork** this repository (Top right corner).
2.  Navigate to `02-THE-PLAYBOOK/01-annual-closure`.
3.  Download the **Excel Template**.
4.  Use it to capture your team's "Hidden Work" (Non-ITSM tickets).

## AI Agent Skills (13 Ready-to-Use Playbooks)

Each skill is an open Agent Skills folder: [`skills/<slug>/SKILL.md`](./skills/README.md). Assistants read the `name` and `description`, then follow the playbook when the task matches. Humans can read the same files as concise operating guides.

### Strategy & Higher-Ed IT

| Skill | Playbook |
|-------|----------|
| EDUCAUSE Higher-Ed IT Framework | [`skills/educause-higher-ed-it-framework/SKILL.md`](./skills/educause-higher-ed-it-framework/SKILL.md) |
| Good Strategy Bad Strategy | [`skills/good-strategy-bad-strategy/SKILL.md`](./skills/good-strategy-bad-strategy/SKILL.md) |
| Blue Ocean Strategy | [`skills/blue-ocean-strategy/SKILL.md`](./skills/blue-ocean-strategy/SKILL.md) |
| Team Topologies | [`skills/team-topologies/SKILL.md`](./skills/team-topologies/SKILL.md) |

### Governance, Risk & Compliance

| Skill | Playbook |
|-------|----------|
| ISO 27001:2022 ISMS | [`skills/iso-27001-2022-isms/SKILL.md`](./skills/iso-27001-2022-isms/SKILL.md) |
| Audit & Compliance Readiness | [`skills/audit-compliance-readiness/SKILL.md`](./skills/audit-compliance-readiness/SKILL.md) |
| Vendor & Contract Negotiation | [`skills/vendor-contract-negotiation/SKILL.md`](./skills/vendor-contract-negotiation/SKILL.md) |

### Service Quality & Operations

| Skill | Playbook |
|-------|----------|
| TechQual+ IT Service Assessment | [`skills/techqual-it-service-assessment/SKILL.md`](./skills/techqual-it-service-assessment/SKILL.md) |
| MISO Survey IT & Library Assessment | [`skills/miso-survey-it-library-assessment/SKILL.md`](./skills/miso-survey-it-library-assessment/SKILL.md) |
| IT Change & Incident Discipline | [`skills/it-change-incident-discipline/SKILL.md`](./skills/it-change-incident-discipline/SKILL.md) |
| SOP & Runbook Builder | [`skills/sop-runbook-builder/SKILL.md`](./skills/sop-runbook-builder/SKILL.md) |

### Leadership & Communication

| Skill | Playbook |
|-------|----------|
| High Output Management | [`skills/high-output-management/SKILL.md`](./skills/high-output-management/SKILL.md) |
| Executive & Board Briefing | [`skills/executive-board-briefing/SKILL.md`](./skills/executive-board-briefing/SKILL.md) |

See [`skills/README.md`](./skills/README.md) for the Agent Skills layout and loading notes.

## How to Use the AI Skills

1. Copy the skill folder you need (for example `skills/iso-27001-2022-isms/`).
2. Place it where your assistant looks for skills:
   * **Cursor:** `.cursor/skills/iso-27001-2022-isms/`
   * **Claude Code:** `.claude/skills/iso-27001-2022-isms/`
   * **Grok Bot / Notion AI:** import or attach the skill folder or `SKILL.md`
3. Ask the assistant to apply that playbook to your current strategy, audit, service review, or briefing.
4. Keep the human folders in this repository as the source of operating culture; use the skills to apply that culture in day-to-day work.

## Core Philosophy
1.  **Stability is the Feature:** Boring is good.
2.  **People are not Consumables:** If it requires a hero, the system is broken.
3.  **Visibility Kills Politics:** Track the hidden work to prove value.

---
*Shared under MIT License. Build systems that outlast you.*

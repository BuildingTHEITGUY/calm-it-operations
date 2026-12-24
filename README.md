# 🌱 Calm IT Operations
### A Human-Centric IT Operations Playbook + AI Agent Skills for Sustainable, World-Class Delivery

![License](https://img.shields.io/badge/license-MIT-green) ![Status](https://img.shields.io/badge/status-active-blue)

![The Calm IT Operating System](./assets/calm-it-operating-system.png)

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

* **[`00-START-HERE`](./00-START-HERE/)**: **Start Here: Visual Walkthrough & Role Paths.** Onboarding for IT Managers, Directors, and higher-ed IT leaders.
* **[`01-FOUNDATION`](./01-FOUNDATION/)**: The mindset: Stability > Speed.
* **[`02-THE-PLAYBOOK`](./02-THE-PLAYBOOK/)**: Practical templates (Excel) & guides — [`01-annual-closure`](./02-THE-PLAYBOOK/01-annual-closure/ay-closure-guide.md) for hidden-work capture, and [`02-annual-kpi-evidence`](./02-THE-PLAYBOOK/02-annual-kpi-evidence/annual-kpi-guide.md) for evidence-based staff KPIs.
* **[`03-TEAM-CULTURE`](./03-TEAM-CULTURE/)**: Hiring & preventing burnout.
* **[`04-GOVERNANCE-AUDIT`](./04-GOVERNANCE-AUDIT/)**: ISO 27001 & Audit readiness.
* **[`05-UNWRITTEN-RULES`](./05-UNWRITTEN-RULES/)**: Managing politics and saying "No".
* **[`skills/`](./skills/)**: 13 ready-to-use AI Agent Skills (`SKILL.md` playbooks).
* **[`assets/`](./assets/)**: Visual walkthrough diagrams for the playbook and skill picker.

## 🚀 How to Use
1.  Open **[`00-START-HERE/how-to-use-this.md`](./00-START-HERE/how-to-use-this.md)** and pick a role path.
2.  Walk the folders in order, from mindset to unwritten rules.
3.  When you reach annual closure, download [`ay-closure-template.xlsx`](./02-THE-PLAYBOOK/01-annual-closure/ay-closure-template.xlsx) and capture "Hidden Work" (Non-ITSM tickets).
4.  When you set staff goals, download [`it-staff-kpi-evidence-tracker.xlsx`](./02-THE-PLAYBOOK/02-annual-kpi-evidence/it-staff-kpi-evidence-tracker.xlsx) and run the [annual KPI evidence guide](./02-THE-PLAYBOOK/02-annual-kpi-evidence/annual-kpi-guide.md): paired KPIs in January, proof in 1:1s, ratings in December.
5.  Load the matching skill from [`skills/`](./skills/) when a live job appears: a board paper, an audit, a vendor quote, a survey, or an SOP.

## AI Agent Skills (13 Ready-to-Use Playbooks)

Each skill is an open Agent Skills folder: [`skills/<slug>/SKILL.md`](./skills/README.md). Assistants read the `name` and `description`, then follow the playbook when the task matches. Humans can read the same files as concise operating guides.

Copy a starter prompt, paste it into your assistant, and add your local facts.

### Strategy & Higher-Ed IT

| Skill | Playbook | Starter Prompt |
|-------|----------|----------------|
| EDUCAUSE Higher-Ed IT Framework | [`skills/educause-higher-ed-it-framework/SKILL.md`](./skills/educause-higher-ed-it-framework/SKILL.md) | Using the EDUCAUSE skill, benchmark our campus IT annual plan against current sector priorities and list the three gaps I should brief to leadership. |
| Good Strategy Bad Strategy | [`skills/good-strategy-bad-strategy/SKILL.md`](./skills/good-strategy-bad-strategy/SKILL.md) | Audit this IT strategy draft with Good Strategy Bad Strategy. Name the diagnosis, guiding policy, and coherent actions, and cut the fluff. |
| Blue Ocean Strategy | [`skills/blue-ocean-strategy/SKILL.md`](./skills/blue-ocean-strategy/SKILL.md) | Apply Blue Ocean Strategy to our service desk offering. Build an ERRC grid and a strategy canvas against the current internal experience. |
| Team Topologies | [`skills/team-topologies/SKILL.md`](./skills/team-topologies/SKILL.md) | Review our IT team structure with Team Topologies. Flag cognitive overload, unclear ownership, and the interaction modes we should declare. |

### Governance, Risk & Compliance

| Skill | Playbook | Starter Prompt |
|-------|----------|----------------|
| ISO 27001:2022 ISMS | [`skills/iso-27001-2022-isms/SKILL.md`](./skills/iso-27001-2022-isms/SKILL.md) | Using the ISO 27001:2022 skill, review our draft Statement of Applicability. Flag unassessed Annex A controls and weak justifications. |
| Audit & Compliance Readiness | [`skills/audit-compliance-readiness/SKILL.md`](./skills/audit-compliance-readiness/SKILL.md) | Score our audit readiness 0–10. List missing evidence for change, access, backup, patch, and incidents from the last 90 days. |
| Vendor & Contract Negotiation | [`skills/vendor-contract-negotiation/SKILL.md`](./skills/vendor-contract-negotiation/SKILL.md) | Review this vendor renewal quote. Score it 0–10, flag lock-in and SLA gaps, and draft the calibrated questions I should send back. |

### Service Quality & Operations

| Skill | Playbook | Starter Prompt |
|-------|----------|----------------|
| TechQual+ IT Service Assessment | [`skills/techqual-it-service-assessment/SKILL.md`](./skills/techqual-it-service-assessment/SKILL.md) | Help me plan a TechQual+ survey: confirm the 13 core items, sampling notes, and how we will turn Adequacy Gaps into an owned action plan. |
| MISO Survey IT & Library Assessment | [`skills/miso-survey-it-library-assessment/SKILL.md`](./skills/miso-survey-it-library-assessment/SKILL.md) | We are considering a MISO cycle with the library. Outline the steering setup, item choices, and how importance vs satisfaction should set priorities. |
| IT Change & Incident Discipline | [`skills/it-change-incident-discipline/SKILL.md`](./skills/it-change-incident-discipline/SKILL.md) | Review this planned production change. Classify the risk tier and check window, backup, validation, rollback, and post-change verification. |
| SOP & Runbook Builder | [`skills/sop-runbook-builder/SKILL.md`](./skills/sop-runbook-builder/SKILL.md) | Turn these messy ticket notes into a 1-page SOP with RBAC, numbered steps, a verification check, and a clear escalation path. |

### Leadership & Communication

| Skill | Playbook | Starter Prompt |
|-------|----------|----------------|
| High Output Management | [`skills/high-output-management/SKILL.md`](./skills/high-output-management/SKILL.md) | Review my calendar and 1:1 notes with High Output Management. Cut low-leverage meetings and propose paired output and quality KPIs for the team. |
| Executive & Board Briefing | [`skills/executive-board-briefing/SKILL.md`](./skills/executive-board-briefing/SKILL.md) | Rewrite this technical budget request as a 1-page executive memo. Lead with the decision, options, cost, risk, and the ask. |

See [`skills/README.md`](./skills/README.md) for the skill-picker diagram, Agent Skills layout, and loading notes.

## How to Use the AI Skills

1. Copy the skill folder you need (for example `skills/iso-27001-2022-isms/`).
2. Place it where your assistant looks for skills:
   * **Cursor:** `.cursor/skills/iso-27001-2022-isms/`
   * **Claude Code:** `.claude/skills/iso-27001-2022-isms/`
   * **Grok Bot / Notion AI:** import or attach the skill folder or `SKILL.md`
3. Paste the starter prompt for that skill, then add constraints, audience, dates, and source documents.
4. Keep the human folders in this repository as the source of operating culture; use the skills to apply that culture in day-to-day work.

## Core Philosophy
1.  **Stability is the Feature:** Boring is good.
2.  **People are not Consumables:** If it requires a hero, the system is broken.
3.  **Visibility Kills Politics:** Track the hidden work to prove value.

---
*Shared under MIT License. Build systems that outlast you.*

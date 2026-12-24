# AI Agent Skills

This folder holds **13 open Agent Skills** for Calm IT Operations. Each skill is a folder with a `SKILL.md` file: YAML frontmatter (`name` and `description`) plus Markdown instructions an AI assistant can follow.

These playbooks sit beside the human guides in [`00-START-HERE`](../00-START-HERE/) through [`05-UNWRITTEN-RULES`](../05-UNWRITTEN-RULES/). People can read them directly. Assistants load them when a matching task appears.

![Which AI Skill Should I Use Right Now?](../assets/skill-picker-matrix.png)

## Which skill, and what to paste

Pick the live situation. Load the folder. Paste the starter prompt. Then add your constraints, audience, dates, and source documents.

| Situation | Skill | Starter Prompt |
|-----------|--------|----------------|
| Board or committee proposal | [`executive-board-briefing`](./executive-board-briefing/SKILL.md) | Rewrite this technical budget request as a 1-page executive memo. Lead with the decision, options, cost, risk, and the ask. |
| ISO 27001 audit or SoA review | [`iso-27001-2022-isms`](./iso-27001-2022-isms/SKILL.md) | Review our draft Statement of Applicability. Flag unassessed Annex A controls and weak justifications. |
| Vendor quote or renewal pushback | [`vendor-contract-negotiation`](./vendor-contract-negotiation/SKILL.md) | Review this vendor renewal quote. Score it 0–10, flag lock-in and SLA gaps, and draft the questions I should send back. |
| Change window or incident review | [`it-change-incident-discipline`](./it-change-incident-discipline/SKILL.md) | Review this planned production change. Classify the risk tier and check window, backup, validation, rollback, and verification. |
| Service quality survey | [`techqual-it-service-assessment`](./techqual-it-service-assessment/SKILL.md) | Help me plan a TechQual+ survey and turn Adequacy Gaps into an owned action plan. |
| Library + IT outcomes survey | [`miso-survey-it-library-assessment`](./miso-survey-it-library-assessment/SKILL.md) | Outline a MISO cycle with the library and how importance vs satisfaction should set priorities. |
| Team structure or handoff pain | [`team-topologies`](./team-topologies/SKILL.md) | Review our IT team structure. Flag cognitive overload, unclear ownership, and interaction modes we should declare. |
| Strategy reset or annual plan | [`good-strategy-bad-strategy`](./good-strategy-bad-strategy/SKILL.md) | Audit this IT strategy draft. Name the diagnosis, guiding policy, and coherent actions, and cut the fluff. |
| Higher-ed benchmarking | [`educause-higher-ed-it-framework`](./educause-higher-ed-it-framework/SKILL.md) | Benchmark our campus IT annual plan against current sector priorities and list three gaps for leadership. |
| Differentiated service design | [`blue-ocean-strategy`](./blue-ocean-strategy/SKILL.md) | Apply Blue Ocean Strategy to our service desk offering. Build an ERRC grid and a strategy canvas. |
| Daily audit habits | [`audit-compliance-readiness`](./audit-compliance-readiness/SKILL.md) | Score our audit readiness 0–10 and list missing evidence from the last 90 days. |
| SOP or runbook creation | [`sop-runbook-builder`](./sop-runbook-builder/SKILL.md) | Turn these messy ticket notes into a 1-page SOP with RBAC, steps, verification, and escalation. |
| 1:1s, KPIs, meeting load | [`high-output-management`](./high-output-management/SKILL.md) | Review my calendar and 1:1 notes. Cut low-leverage meetings and propose paired output and quality KPIs. |

## Layout

The open [Agent Skills](https://agentskills.io) format is one folder per skill:

```
skills/
└── <slug>/
    └── SKILL.md    # required: name, description, and instructions
```

Optional `scripts/`, `references/`, or `assets/` folders can sit next to `SKILL.md`. These 13 skills keep everything in `SKILL.md`.

| Folder | Skill |
|--------|--------|
| [`audit-compliance-readiness`](./audit-compliance-readiness/SKILL.md) | Audit & Compliance Readiness |
| [`blue-ocean-strategy`](./blue-ocean-strategy/SKILL.md) | Blue Ocean Strategy |
| [`educause-higher-ed-it-framework`](./educause-higher-ed-it-framework/SKILL.md) | EDUCAUSE Higher-Ed IT Framework |
| [`executive-board-briefing`](./executive-board-briefing/SKILL.md) | Executive & Board Briefing |
| [`good-strategy-bad-strategy`](./good-strategy-bad-strategy/SKILL.md) | Good Strategy Bad Strategy |
| [`high-output-management`](./high-output-management/SKILL.md) | High Output Management |
| [`iso-27001-2022-isms`](./iso-27001-2022-isms/SKILL.md) | ISO 27001:2022 ISMS |
| [`it-change-incident-discipline`](./it-change-incident-discipline/SKILL.md) | IT Change & Incident Discipline |
| [`miso-survey-it-library-assessment`](./miso-survey-it-library-assessment/SKILL.md) | MISO Survey IT & Library Assessment |
| [`sop-runbook-builder`](./sop-runbook-builder/SKILL.md) | SOP & Runbook Builder |
| [`team-topologies`](./team-topologies/SKILL.md) | Team Topologies |
| [`techqual-it-service-assessment`](./techqual-it-service-assessment/SKILL.md) | TechQual+ IT Service Assessment |
| [`vendor-contract-negotiation`](./vendor-contract-negotiation/SKILL.md) | Vendor & Contract Negotiation |

Copy the **whole skill folder**, not only the Markdown file. The folder name is the skill slug.

## How to load a skill

### Cursor

Copy one or more skill folders into a project or personal skills directory:

- Project: `.cursor/skills/<slug>/SKILL.md`
- Personal: `~/.cursor/skills/<slug>/SKILL.md`

Cursor also reads `.agents/skills/` and `.claude/skills/`. Restart the chat or agent session after copying so the skill is discovered. Then paste the starter prompt for that skill.

### Claude Code

- Project: `.claude/skills/<slug>/SKILL.md`
- Personal: `~/.claude/skills/<slug>/SKILL.md`

Claude Code loads the skill when the task matches the `description`, or when you invoke it by name. You can still paste the starter prompt to force the playbook on a specific draft.

### Grok Bot

Import or attach the skill folder (or its `SKILL.md`) in Grok Bot so the assistant can use the playbook in later turns. Keep the original folder name so the skill stays easy to find. After it is attached, paste the starter prompt and your local facts.

### Notion AI and other assistants

Paste or import the `SKILL.md` body into Notion AI, ChatGPT, Gemini, or any assistant that accepts custom instructions. For tools that support Agent Skills natively, drop the folder into that product's skills directory. If the tool has no skills folder, open the matching `SKILL.md`, share it with the assistant, and ask it to follow that playbook for the current task.

### Any assistant

If the tool has no skills folder, open the matching `SKILL.md`, share it with the assistant, and ask it to follow that playbook for the current task.

## Using a skill well

1. Pick the skill that matches the job (strategy, audit, service quality, or leadership).
2. Give the assistant the local facts it needs: constraints, audience, dates, and source documents.
3. Ask for the skill's scoring, diagnostic, or template output.
4. Review the result as the accountable IT leader. The skill is a playbook, not a substitute for judgment.

Return to the [repository README](../README.md) for the human playbook and Core Philosophy. New readers should start at [`00-START-HERE`](../00-START-HERE/how-to-use-this.md).

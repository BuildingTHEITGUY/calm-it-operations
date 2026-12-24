---
name: IT Change & Incident Discipline
description: >-
  Apply SRE and ITIL operational discipline for safe change control, incident
  response, blameless post-mortems, and reducing repeat firefighting. Use when
  planning risky IT changes, writing an incident report or post-mortem,
  designing change/CAB workflows, or improving IT service reliability and SLAs.
---
# IT Change & Incident Discipline

Enterprise SRE and ITIL operational discipline for running reliable IT services with a lean team: safe change control, calm incident response, blameless post-mortems, and systematically eliminating repeat firefighting.

## Core Principle

**Reliability is built before the outage, not during it.** Most IT firefighting comes from unreviewed changes, missing rollback plans, unclear escalation paths, and incidents that get patched without fixing the root cause. Lightweight, consistent change and incident guardrails prevent outages without creating bureaucracy.

## Scoring

**Goal: 10/10.** Score an IT team's operational discipline (or a specific change/incident report) 0–10:
- **9–10:** Risk-tiered change control with tested rollback plans, clear severity levels and comms during incidents, blameless post-mortems with tracked preventive actions, and declining repeat-incident rate.
- **7–8:** Standard changes and post-mortems exist, but rollback testing, change logging, or follow-up action closure is inconsistent.
- **5–6:** Ad-hoc approvals, informal incident handling over chat/email, post-mortems rarely lead to permanent fixes.
- **0–4:** Unlogged production changes, hero-driven firefighting, recurring outages with no root-cause tracking.

## Framework

### 1. Risk-Tiered Change Control (Fast Where Safe, Strict Where Risky)
Classify every change into one of three tiers:
- **Standard (Pre-approved):** Routine, low-risk, documented SOP (e.g., standard user provisioning, routine endpoint patch ring). Logged via ticket template, no CAB delay.
- **Normal (Peer/Manager Reviewed):** Production config, firewall, identity, M365, LMS, or server changes. Requires: *scope, impact window, pre-change backup/snapshot, validation test, and exact rollback steps.*
- **Emergency (Break-Glass):** Active outage or critical security patch. Verbal/manager go-ahead immediately, mandatory ticket and evidence logged within 24 hours.

*Rule:* No production change happens without a ticket ID, a rollback path, and a post-change verification check.

### 2. Calm Incident Response (SEV-1 to SEV-3)
- **Classify severity quickly:**
  - **SEV-1 (Critical):** Campus-wide or core service down (network, identity/M365, LMS during exams, security breach). Immediate incident lead, 30–60 min stakeholder updates.
  - **SEV-2 (Major):** Department or key service degraded with partial workaround. Named owner, updates every 2–4 hours.
  - **SEV-3 (Minor):** Single user or low-impact issue; handled in normal SLA queue.
- **Separate fixing from communicating:** One person leads restoration; the manager handles leadership/user updates so engineers aren't interrupted mid-fix.
- **Restore service first, investigate deep root cause second** (while preserving logs/evidence for security incidents).

### 3. Blameless Post-Mortems (Within 48–72 Hours for SEV-1/2)
Keep every incident review to 1–2 crisp pages:
1. **Executive Summary:** What failed, user impact, duration (with exact timestamps and timezone).
2. **Timeline:** Detection → triage → mitigation → full resolution.
3. **Root Cause & Contributing Factors:** Use 5-Whys; focus on *systems, processes, and missing guardrails*, never blaming individuals.
4. **What Worked / What Didn't:** Detection speed, monitoring gaps, escalation friction.
5. **Preventive Actions:** 2–5 concrete fixes, each with a single owner, ticket ID, and due date.

### 4. Kill Repeat Firefighting (Problem Management)
- Review the top 5 recurring ticket categories monthly.
- Any incident that happens twice gets a permanent fix (automation, monitoring alert, architecture fix, or self-service SOP), not just another manual workaround.

## Quick Diagnostic

| Question | If No | Action |
|----------|-------|--------|
| Does every production change have a ticket, test check, and rollback plan? | Outages and audit gaps | Enforce a 5-field change template |
| Are low-risk standard changes pre-approved via SOPs? | Change queue slows everyone down | Convert top repeat changes to Standard Changes |
| Is there one clear incident lead and stakeholder comms owner for SEV-1? | Chaos and constant interruptions | Split Technical Lead and Comms Lead roles |
| Do SEV-1/2 incidents get a 1-page post-mortem within 72 hours? | Same outages repeat | Require brief blameless post-mortem + action owners |
| Are post-mortem action items tracked to completion? | Paper exercise | Review open preventive actions weekly until closed |

## How to Apply This Skill
1. For a **planned change**: verify risk tier, maintenance window, blast radius, backup, validation test, and rollback steps.
2. For an **incident / post-mortem**: structure a crisp timeline, 5-Whys root cause, impact summary, and owner-assigned preventive actions.
3. For **process improvement**: score current operations (0–10) and identify the top 2–3 recurring firefights to eliminate permanently.

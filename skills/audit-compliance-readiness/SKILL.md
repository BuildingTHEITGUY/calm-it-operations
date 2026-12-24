---
name: Audit & Compliance Readiness
description: >-
  Ensure continuous IT audit, governance, and compliance readiness across ISO
  27001, institutional QA/accreditation, and data-protection laws (such as UAE
  PDPL). Use when preparing for audits, checking new SaaS/AI tools for data
  residency and privacy, reviewing RBAC/change evidence, or updating risk and
  policy registers.
---
# Audit & Compliance Readiness

Build continuous, low-stress audit readiness for IT teams operating under ISO 27001, institutional accreditation/quality assurance, and data-protection regulations (such as UAE PDPL or GDPR).

## Core Principle

**Audit readiness is a byproduct of daily habits, not a last-minute scramble.** If evidence is captured automatically when changes, access grants, backups, and vendor reviews happen, audits take hours instead of weeks. Every control should have one owner, one evidence location, and a clear review cadence.

## Scoring

**Goal: 10/10.** Rate a policy, project, change process, or IT department's audit posture 0–10:
- **9–10:** Evidence captured at the moment of work (tickets, logs, approvals), current Risk & Asset Registers, quarterly RBAC/access reviews, documented data residency/privacy checks, zero undocumented exceptions.
- **7–8:** Core controls operate well, but evidence is scattered across emails/chats or a few periodic reviews are overdue.
- **5–6:** Controls exist informally, but audit evidence must be reconstructed manually before inspections.
- **0–4:** Missing change logs, stale access rights, unreviewed vendor data handling, no risk register ownership.

## Framework

### 1. Evidence-by-Default (The 5 Core Audit Trails)
Make sure every routine IT process leaves a clean, searchable trail in one system of record:
1. **Change Management:** Ticket ID + approval + implementation record + post-change verification (especially for emergency changes).
2. **Access Control & RBAC:** Joiner/mover/leaver tickets, MFA/PIM enforcement logs, and quarterly privileged-access reviews.
3. **Backup & DR Testing:** Automated backup status plus dated, screenshot-backed restore tests (not just "backup succeeded" logs).
4. **Vulnerability & Patch Management:** Monthly scan/patch compliance reports plus documented exceptions with expiry dates.
5. **Incident & Security Events:** Logged incidents, root-cause records, and closure evidence.

### 2. Data Protection & Residency Gate (Pre-Adoption Check)
Before approving any new SaaS, AI tool, or cloud service, check five items:
- **Data classification:** Does it touch personal, student, HR, financial, or confidential leadership data?
- **Data residency & transfer:** Where is data stored and processed (in-region vs. cross-border), and does it comply with local data-protection law (e.g., UAE PDPL)?
- **Retention & AI training:** Does the vendor train models on customer data? Can data be deleted on contract exit?
- **Identity & security:** SSO/MFA support, RBAC, audit logs, SOC 2 / ISO 27001 attestation.
- **Approved exception:** If any gap exists, document the risk, mitigation, and leadership sign-off with a review date.

### 3. Living Governance Artifacts (Keep Small & Current)
Maintain four lightweight registers rather than dusty binders:
- **Asset & Service Inventory:** System, owner, criticality, backup status, hosting location.
- **Risk Register:** Top 10–15 real risks (likelihood, impact, mitigation, owner, next review date).
- **Policy Register:** Active policies, version, owner, approval date, annual review date.
- **Exceptions Register:** Any temporary waiver (e.g., legacy MFA exception), reason, compensating control, and hard expiry date.

### 4. Pre-Audit 30-Day Readiness Sprint
1. Pull sample evidence for the last 90 days across the 5 core audit trails.
2. Flag missing approvals, stale privileged accounts, or overdue policy reviews immediately.
3. Package evidence into one structured folder/index mapped directly to the auditor's control list.

## Quick Diagnostic

| Question | If No | Action |
|----------|-------|--------|
| Can you pull 90 days of approved change records in under 10 minutes? | Audit scramble risk | Mandate ticket + approval evidence on all changes |
| Are privileged/admin accounts reviewed at least quarterly? | Access-control finding | Schedule recurring quarterly RBAC/PIM audit |
| Have backups been restore-tested with dated proof this quarter? | DR finding | Run and log a timed restore test |
| Does every new AI/SaaS tool pass a privacy & residency check? | PDPL / shadow-IT exposure | Enforce the 5-point Pre-Adoption Gate |
| Does every control exception have an owner and expiry date? | Permanent hidden risk | Log all waivers in an Exceptions Register |

## How to Apply This Skill
1. When reviewing a **policy, project, or new tool**: run the 5-point Data Protection & Residency Gate and flag missing controls or evidence requirements.
2. When preparing for an **audit or QA review**: score readiness (0–10), list missing evidence items by priority, and produce a clean evidence checklist with owners and due dates.
3. Keep all compliance artifacts concise, plain-language, and tied to actual daily workflows.

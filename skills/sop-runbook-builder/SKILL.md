---
name: SOP & Runbook Builder
description: >-
  Turn recurring IT tickets, escalations, and specialist knowledge into crisp,
  1-page X-as-a-Service SOPs and runbooks with clear RBAC boundaries,
  verification checks, and escalation paths. Use when documenting a repeatable
  IT procedure, reducing escalations to senior staff, or building a Notion
  knowledge base.
---
# SOP & Runbook Builder

Turn recurring IT tickets, escalations, and tribal knowledge into crisp, 1-page X-as-a-Service SOPs and runbooks so frontline staff or users can resolve requests consistently without escalating to senior engineers or managers.

## Core Principle

**If a task happens three times, write a 1-page runbook—not a 20-page manual.** Long documentation goes unread and rots. A great SOP is scannable in 60 seconds, states exact permissions/RBAC boundaries, gives step-by-step actions with verification checks, and defines the exact trigger for escalation.

## Scoring

**Goal: 10/10.** Score an SOP or runbook 0–10:
- **9–10:** Fits on 1–2 pages, clear trigger/scope, explicit RBAC/prerequisites, numbered copy-pasteable steps, verification check, clear escalation path, named owner and review date.
- **7–8:** Steps are accurate, but missing verification checks, escalation criteria, or ownership/review metadata.
- **5–6:** Written as narrative paragraphs or assumes tribal knowledge that only one specialist has.
- **0–4:** Outdated, missing permissions/paths, or forces every request back to the same specialist.

## Framework

### 1. The 1-Page SOP Template
Keep every SOP in this exact, predictable structure:
1. **Header Block:**
   - *Title:* Action-oriented (e.g., *"Assign Microsoft 365 Copilot Licence"* or *"Handle LockDown Browser Exam Flag"*).
   - *Owner & Backup:* Single domain owner + named backup.
   - *Target Audience:* Who can execute this (e.g., IT Support Tier 1/2, Infra, Self-Service User).
   - *SLA & Last Reviewed:* Expected turnaround + next quarterly review date.
2. **When to Use (Trigger & Scope):** What request or alert starts this SOP, and what is explicitly *out of scope*.
3. **Prerequisites & Access (RBAC):** Required roles, ticket fields, approvals (e.g., manager sign-off, SDP ticket ID), or PIM elevation needed before starting.
4. **Step-by-Step Procedure:** Numbered steps (5–10 max). Use exact menu names, commands, or ticket templates. Bold critical warnings.
5. **Verification (Definition of Done):** How to confirm the fix or request actually worked before closing the ticket.
6. **Troubleshooting & Escalation Path:** Top 2–3 common hiccups, plus the exact condition and queue to escalate (never "email the manager").
7. **Audit / Evidence Note:** What screenshot, log, or ticket field must be saved before closing (if applicable).

### 2. Design Rules for High Adoption
- **One SOP = one job:** Don't merge provisioning, troubleshooting, and policy into one giant page.
- **Test on someone who didn't write it:** If a Tier-1 support engineer or backup can't complete the task using only the SOP, tighten the missing step.
- **Link directly from ticket templates:** Put the SOP link inside the service desk request type so staff see it at the moment of work.
- **Retire or refresh quarterly:** Stale SOPs destroy trust—keep a review date on every page.

## Quick Diagnostic

| Question | If No | Action |
|----------|-------|--------|
| Can a backup or Tier-1 staff member run this without asking the specialist? | Tribal knowledge still hidden | Add exact clicks, commands, and prerequisites |
| Are required approvals and RBAC boundaries stated at the top? | Security/compliance slip | Add a Prerequisites & RBAC block |
| Is there an explicit Verification step before closing the ticket? | High reopen rate | Add a 1-line "Confirm it worked" check |
| Is the escalation trigger concrete (and routed via ticket, not ad-hoc chat)? | Bounces back to manager | Define exact escalation criteria and queue |
| Is there a named owner and review date? | Doc will silently rot | Assign owner + 90-day review date |

## How to Apply This Skill
1. Gather the raw material (a solved ticket, chat thread, email instructions, or rough notes from a specialist).
2. Convert it into the crisp 1-Page SOP Template above—stripping fluff, adding RBAC/approval gates, verification steps, audit evidence notes, and an exact escalation path.
3. Flag any missing detail as `[TBC]` so the domain owner can verify it in 2 minutes.

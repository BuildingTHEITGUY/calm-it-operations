---
name: "ISO 27001:2022 ISMS"
description: "Design, operate, assess, and mature an ISO/IEC 27001:2022 Information Security Management System (ISMS) across Clauses 4–10 and the 93 Annex A controls (Organizational, People, Physical, Technological). Use when defining ISMS scope and governance, assessing Annex A control applicability and building a Statement of Applicability (SoA), reviewing evidence quality, mapping ISMS policies, preparing internal audits or management reviews, tracking nonconformities and corrective actions (CAPA), or evaluating ISO 27001 certification readiness."
---
# ISO 27001:2022 ISMS

A practical, audit-disciplined playbook for designing, operating, assessing, and maturing an Information Security Management System (ISMS) aligned to ISO/IEC 27001:2022 (Clauses 4–10 and the 93 Annex A controls).

## Core Principle

**An ISMS is a documented decision and evidence system, not a checkbox count.** Listing 93 Annex A controls is an inventory, not compliance; draft policies and placeholder links are not evidence; and "unassessed" means unknown, not compliant or failed. Every control decision must tie back to approved scope, risk treatment, legal/contractual obligations, an accountable owner, and reviewer-verified evidence.

## Scoring

**Goal: 10/10.** Rate an ISMS programme, control review, or certification-readiness package 0–10:
- **9–10:** Approved scope and governance; Clauses 4–10 documented information complete; risk assessment and treatment plan approved; all 93 Annex A controls assessed with clear inclusion/exclusion justifications in an approved Statement of Applicability (SoA); applicable controls have named owners and reviewer-verified, current evidence; internal audit, management review, and corrective actions (CAPA) operating on cadence.
- **7–8:** Scope, risk method, and most priority controls are assessed with real evidence, but some controls remain unassessed or internal audit/management review cycles are incomplete.
- **5–6:** Control register and draft policies exist, but applicability decisions, risk links, or verified evidence are largely incomplete.
- **0–4:** Unconfirmed scope, no risk treatment plan or SoA, draft policies treated as operating controls, or missing evidence verification.

## Framework

### 1. Mandatory Management System (Clauses 4–10)
Annex A alone is not an ISMS. Clauses 4–10 are mandatory for every ISO/IEC 27001:2022 ISMS:
- **Clause 4 (Context):** Internal/external issues (including climate-change considerations per the 2024 amendment), interested parties and legal/contractual obligations, and a clearly bounded, formally approved **ISMS Scope** (noting interfaces, shared responsibilities, and outsourced dependencies—outsourcing never excludes a control from consideration).
- **Clause 5 (Leadership):** Executive sponsor, accountable ISMS owner, formal **Information Security Policy** (umbrella policy, Clause 5.2), and assigned roles/authorities.
- **Clause 6 (Planning):** Risk assessment methodology, risk acceptance criteria, risk treatment plan, **Statement of Applicability (SoA)**, and measurable information security objectives.
- **Clause 7 (Support):** Resources, staff competence and training records, security awareness, communication plan, and controlled documented information.
- **Clause 8 (Operation):** Operational planning/control, scheduled risk assessments, and execution of the risk treatment plan.
- **Clause 9 (Performance Evaluation):** Monitoring/measurement metrics, impartial **Internal Audit**, and formal **Management Review** with recorded minutes and decisions.
- **Clause 10 (Improvement):** Nonconformity tracking, root-cause analysis, **Corrective Actions (CAPA)** verified for effectiveness, and continual improvement.

### 2. The 93 Annex A Controls (4 Themes)
ISO/IEC 27001:2022 organises its 93 reference controls into four themes:
- **A.5 Organizational (37 controls):** Policies, roles, asset inventory & classification, identity & access rights, supplier & cloud security, incident management, ICT continuity, legal/privacy compliance.
- **A.6 People (8 controls):** Screening, terms of employment, awareness/training, disciplinary process, termination/role change, remote working, security event reporting.
- **A.7 Physical (14 controls):** Perimeters, entry controls, securing offices/facilities, physical monitoring, environmental threats, equipment siting/maintenance/disposal, clear desk/screen.
- **A.8 Technological (34 controls):** User endpoints, privileged access, authentication, malware protection, vulnerability management, configuration management, backup, logging & monitoring, network security, cryptography, secure development & change control.

**Priority starting clusters (risk-first sequencing, not automatic mandates):**
1. Governance & assets (A.5.1–5.3, A.5.9, A.5.12)
2. Identity & access (A.5.15–5.18, A.8.2–8.5)
3. Suppliers & cloud (A.5.19–5.23)
4. Incident response & resilience (A.5.24–5.28, A.5.30, A.8.13)
5. Technical protection & monitoring (A.8.1, A.8.7–8.9, A.8.15–8.16, A.8.20, A.8.24)
6. People, physical & privacy (A.6.3, A.6.8, A.7.1–7.5, A.5.34 — coordinated with HR, Facilities, Legal)

### 3. Statement of Applicability (SoA) & Honest Measurement
ISO does not automatically require all 93 controls. For every control:
1. Decide **Applicable** or **Not applicable** within the approved scope (based on risk treatment, legal/regulatory/contractual obligations, and approved policies—never mark a control mandatory just because peers use it).
2. Record a clear **justification** for inclusion or exclusion, and add any necessary custom controls beyond Annex A.
3. Assign a named **control owner**, link relevant enterprise risks and policies, and set a review date.

**Measurement discipline:**
- `Applicability Progress = (Applicable + Not Applicable) ÷ 93`
- `Verified Implementation = Applicable Controls Marked Verified ÷ Applicable Controls` (report only once applicability is established)
- Neither metric is a certification score or proof of security effectiveness. Never inflate counts with unassessed items or unreviewed placeholders.

### 4. Evidence Quality & Verification Rules
- **System-of-record links only:** Keep restricted evidence in its approved system of record and link it with permission controls; never copy passwords, secrets, raw personal data, or detailed vulnerability dumps into an ISMS tracker.
- **Reuse authoritative registers:** Link existing enterprise risk registers, training/competence logs, and supplier/subscription trackers rather than duplicating them.
- **Draft ≠ Operating Control:** A draft or unapproved policy, a template, or a placeholder row is never evidence of implementation.
- **Verified means reviewed:** Mark a control or evidence item **Verified** only after a named reviewer inspects current, relevant evidence and records the review date and next review date.
- **Retention:** Archive superseded policies and evidence; never delete audit trails without formal approval.

### 5. Policy Architecture
Keep policies short and stable; put operational detail in standards and SOPs:
- **1 Mandatory Umbrella Information Security Policy** (Clause 5.2, A.5.1) approved by leadership.
- **Topic-specific policies** driven by scope and risk: Acceptable Use, Access Control & Identity, Risk Management, Data Classification & Privacy, Backup & Data Security, Asset Lifecycle & Disposal, Mobile/Remote/BYOD, Incident Management, Supplier & Cloud Security, ICT Continuity & DR, Operations Security (change/patch/logging/network), Cryptography, and Secure Development (if in scope). Coordinate HR Security and Physical Security policies with HR and Facilities.

### 6. Five-Stage Implementation Lifecycle
1. **Foundation & Scope:** Confirm boundary, executive sponsor, ISMS owner, interested parties, legal obligations, and risk method.
2. **Risk Assessment & Applicability:** Inventory assets, run risk assessment, approve risk treatment plan, assess all 93 Annex A controls, and draft the SoA.
3. **Implementation & Evidence:** Remediate gaps, approve policies, collect and verify current evidence across priority clusters, and approve the SoA.
4. **Internal Audit, Management Review & Improvement:** Run an impartial internal audit, log nonconformities and corrective actions, verify CAPA effectiveness, and hold formal Management Review.
5. **External Certification Review (optional):** Stage 1 (documentation/readiness review) followed by Stage 2 (operating effectiveness audit).

## Quick Diagnostic

| Question | If No | Action |
|----------|-------|--------|
| Is the ISMS scope formally approved with clear boundaries and interfaces? | Unbounded audit scope | Draft and get sign-off on scope, exclusions, and shared responsibilities |
| Are Clauses 4–10 documented information items tracked alongside Annex A? | Missing mandatory ISMS clauses | Add scope, risk method/treatment, objectives, audit, and management review records |
| Has every applicable/excluded Annex A control got a written justification? | Incomplete Statement of Applicability | Complete SoA inclusion/exclusion rationale tied to risk and obligations |
| Has a named reviewer verified current evidence for each "Verified" control? | False readiness score | Audit evidence links; downgrade placeholders and draft policies to unverified |
| Are enterprise risk, training, and supplier registers linked rather than duplicated? | Stale, conflicting records | Link authoritative sources as evidence |
| Are monthly operational reviews, quarterly management reviews, and internal audits scheduled? | Stalled ISMS | Set governance cadence and log nonconformities/CAPAs |

## How to Apply This Skill
1. When **assessing Annex A controls or updating an SoA**: check scope fit, propose Applicable/Not applicable with a concise justification tied to risk or obligation, identify the likely owner (IT, HR, Facilities, Legal), and specify concrete evidence required for verification.
2. When **reviewing ISMS evidence or policies**: distinguish approved operating evidence from drafts/placeholders, flag overdue policy reviews or missing reviewers, and recommend minimal fixes to close gaps.
3. When **preparing a scorecard or management review**: report Applicability Progress and Verified Implementation honestly using the measurement rules above, highlight top risks/nonconformities, and list concrete decisions needed from leadership.
4. When **planning internal audit or certification readiness**: check all Clauses 4–10 mandatory records first, sample evidence across the six priority control clusters, and produce a prioritised gap/CAPA list with owners and target dates.
5. Always remind stakeholders to consult a licensed copy of ISO/IEC 27001:2022 (including applicable amendments) and ISO/IEC 27002 for authoritative standard wording.

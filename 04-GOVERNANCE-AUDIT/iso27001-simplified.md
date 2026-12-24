# ISO 27001 Simplified

ISO/IEC 27001:2022 is a management system for information security. It is not a shopping list of 93 tools, and it is not a binder you open the week the auditor arrives.

This page is a plain-English map for IT Managers. For the working playbook, load the skills linked at the bottom. Always check a licensed copy of the standard for authoritative wording.

![ISO/IEC 27001:2022 control map](../assets/iso27001-control-map.png)

## What "Certified" Actually Requires

Two layers have to work together.

**Clauses 4–10 are mandatory.** They are the management system:
* **4 Context** — what is in scope, who cares, what obligations apply.
* **5 Leadership** — a sponsor, an ISMS owner, and an approved information security policy.
* **6 Planning** — how you assess risk, what you will treat, the Statement of Applicability, and measurable objectives.
* **7 Support** — people, competence, awareness, and controlled documents.
* **8 Operation** — actually running the risk treatment, including outsourced work.
* **9 Performance** — metrics, internal audit, management review.
* **10 Improvement** — nonconformities, corrective action, and proof the fix worked.

**Annex A is the reference control set:** 93 controls in four themes.
* Organizational: 37
* People: 8
* Physical: 14
* Technological: 34

You do not "implement 93 controls" by writing 93 policy titles. You decide, for each control, whether it applies, why, who owns it, and what evidence shows it is operating.

## Statement of Applicability (SoA)

The SoA is the honest inventory.
1. Mark each control Applicable or Not applicable inside the approved scope.
2. Write the justification. "Peers do it" is not a justification. Risk, law, contract, or policy is.
3. Name an owner. IT will not own every people or physical control; HR and Facilities often do.
4. Link evidence in the system of record. Do not paste secrets or raw personal data into a tracker.

A draft policy is not an operating control. An unassessed control is unknown, not compliant.

## Continuous Evidence, Not Audit Panic

Audit readiness is a byproduct of daily work. Keep five trails clean:
* Change: ticket, approval, implementation, verification.
* Access: joiners, movers, leavers, and quarterly privileged review.
* Backup: restore tests with dates, not only "job succeeded."
* Patch and vulnerability: monthly evidence plus exceptions with expiry.
* Incidents: log, cause, closure.

Review on a cadence. Internal audit and management review are part of the system, not theatre for the certificate.

## Avoiding Compliance Theatre

* Do not buy a tool and call it an ISMS.
* Do not copy another organisation's SoA.
* Do not mark controls Verified because a folder exists.
* Do not hide red items to keep a dashboard green.
* Do not start with Annex A and forget Clauses 4–10.

Start with scope, risk, and the few control clusters that actually reduce harm: governance and assets, identity, suppliers, incident response, technical monitoring, then people and physical controls with the right partners.

## Related AI Skills
* [`skills/iso-27001-2022-isms/SKILL.md`](../skills/iso-27001-2022-isms/SKILL.md) — Clauses 4–10, Annex A, SoA, evidence quality, certification readiness.
* [`skills/audit-compliance-readiness/SKILL.md`](../skills/audit-compliance-readiness/SKILL.md) — daily audit trails, registers, and a 30-day pre-audit sprint.

**Next Step →** [Managing Politics](../05-UNWRITTEN-RULES/managing-politics.md)

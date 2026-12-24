# Stability Over Speed

Speed is easy to applaud. A rushed change that takes a core service down during exams, payroll, or a board meeting is not speed. It is unpaid risk.

Calm IT Operations treats **predictable delivery** as the professional standard. Fast still matters. Fast without a way back is just gambling with other people's day.

![Hero-Driven IT vs Calm IT Operations](../assets/hero-vs-calm-it.png)

## Why Predictable Delivery Wins

In a university or a mid-sized organisation, the most valuable feature is that the service is there.
* Students can sit the exam.
* Staff can teach, pay, and hire.
* Leadership can trust the numbers.

A team that ships a risky change on Friday afternoon may look fast. The same team then spends Monday restoring trust. That is not velocity. That is rework with an audience.

**Rule:** If you cannot explain the blast radius, the test, and the rollback in five lines, the change is not ready.

## Error Budgets and Change Windows

You do not need a large SRE department to use the idea.
* **Error budget:** Agree how much unreliability a service can absorb in a month. If the budget is spent, freeze risky change and spend the time on reliability.
* **Change windows:** Put production changes in known slots. Users can plan. The team can staff the window. Night work becomes the exception.
* **Risk tiers:** Pre-approve routine standard changes. Review normal changes. Allow emergency break-glass, then write the ticket within 24 hours.

A freeze is not punishment. It is the system telling you the truth.

## Breaking Hero Culture

Hero culture feels loyal. It is actually a single point of failure.
* The same two people absorb every Sev-1.
* Knowledge stays in chat threads.
* Leave becomes a risk event.
* Juniors never learn, because the hero always jumps in.

Break it in public, calmly:
1. Name a primary and a backup for every critical service.
2. Require a one-page runbook before a person is the only path.
3. After a serious incident, write a blameless post-mortem within 72 hours.
4. Praise the quiet prevention, not only the dramatic restore.
5. Stop rewarding after-hours work that a change window would have avoided.

If a leader asks why the team will not "just go faster," show the comparison above. Then show the change calendar. Speed without stability is how organisations buy the same outage twice.

## Related AI Skills
* [`skills/it-change-incident-discipline/SKILL.md`](../skills/it-change-incident-discipline/SKILL.md) — risk-tiered change, calm incident response, blameless reviews.
* [`skills/sop-runbook-builder/SKILL.md`](../skills/sop-runbook-builder/SKILL.md) — turn tribal rescue knowledge into a runbook anyone can follow.

**Next Step →** [Academic Year IT Operations Closure](../02-THE-PLAYBOOK/01-annual-closure/ay-closure-guide.md)

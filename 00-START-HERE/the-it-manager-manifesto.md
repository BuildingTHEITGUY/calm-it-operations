# The IT Manager Manifesto

Most IT Managers were not hired to manage. They were promoted because they were the best engineer in the room: the person who could still think clearly at 3 AM, restore the service, and make the incident disappear. Then someone said, *"You're smart, you'll figure it out,"* and handed them a team, a queue, and a calendar full of other people's urgency.

The job changed, even if nobody said so. An IT Manager is paid to **make the team and IT services effective**. That is different from being the fastest firefighter on call. It is also different from keeping everyone happy. A content team that cannot deliver a reliable service is not a well-run team. Calm leadership is the discipline of output, evidence, and trust.

We run IT so other people can do their work without thinking about us.

That is the job. Not heroics. Not a new tool every quarter. Not a culture that rewards the person who answers chat at midnight.

## Principles

1. **Stability is the feature.** Users notice IT when it fails. Boring uptime is the product.
2. **People are not consumables.** If the service needs a human at 3 AM on repeat, the system is broken.
3. **Visibility kills politics.** Hidden work becomes someone else's story. Write it down.
4. **Documentation is kindness.** The next person on call should not need you in the room.
5. **We build for the five-year horizon.** Band-aids rot. Vanilla beats a clever hack.

## Anti-Patterns We Refuse

* Celebrating the weekend rescue and ignoring the missing rollback plan.
* Letting hallway asks and VIP chats bypass the queue.
* Measuring the team by how busy they look.
* Treating audit week as the first time evidence is collected.
* Hiring "rockstars" who will not write anything down.
* Saying yes to every request and calling the resulting delay "agility."

## Operating Commitments

* Every production change has a ticket, a test, and a way back.
* Every interrupt has an owner on triage, so makers can finish work.
* Every recurring task that happens three times gets a one-page SOP.
* Every capacity conversation uses the register, not a feeling.
* Every executive brief leads with the decision, the risk, and the ask.
* Every "no" comes with a trade-off: not now, not this way, or not without dropping something else.

## What Calm Looks Like

The queue is honest. The on-call phone is quiet more often than not. New staff can follow a runbook. Leadership can see load. Auditors can see evidence. People can take leave.

**Keep it calm. Keep it running.**

## The 9-Sentence Calm IT Manager Diagnostic

![Exhibit 07 · The Calm IT Manager Diagnostic](../assets/calm-it-manager-diagnostic.png)

Read each statement honestly. If it is an unqualified yes, mark **Yes**. If you hesitate, or you only half-do it, mark **No**. There is no partial credit. A hesitated Yes is a No, and every **No** routes you to the playbook that repairs that standard.

The binary self-audit format is inspired by Raw Signal Group's diagnostic practice. The nine statements below are original, and they are written for IT Services and IT Operations leadership.

| # | Statement | Yes / No | If No, open this |
|---|-----------|----------|------------------|
| 01 | I can clearly explain my job as an IT Manager—making the team and services effective, not being the fastest firefighter on call. | | [`01-FOUNDATION/it-ops-philosophy.md`](../01-FOUNDATION/it-ops-philosophy.md) · [`skills/high-output-management/SKILL.md`](../skills/high-output-management/SKILL.md) |
| 02 | Our core services run predictably with change windows, testing, and rollback plans—without relying on weekend heroics. | | [`01-FOUNDATION/stability-over-speed.md`](../01-FOUNDATION/stability-over-speed.md) · [`skills/it-change-incident-discipline/SKILL.md`](../skills/it-change-incident-discipline/SKILL.md) |
| 03 | I capture our team's hidden, non-ticket work so leadership can see real operational load and fund capacity. | | [`02-THE-PLAYBOOK/01-annual-closure/ay-closure-guide.md`](../02-THE-PLAYBOOK/01-annual-closure/ay-closure-guide.md) · [`skills/executive-board-briefing/SKILL.md`](../skills/executive-board-briefing/SKILL.md) |
| 04 | I run consistent 1:1s, deliver direct structured feedback (SBI), run deliberate meetings, and shield my engineers' focus time from drive-by interrupts. | | [`03-TEAM-CULTURE/protecting-focus-time.md`](../03-TEAM-CULTURE/protecting-focus-time.md) · [`skills/high-output-management/SKILL.md`](../skills/high-output-management/SKILL.md) |
| 05 | Every recurring operational task done three times has a one-page SOP that someone else can run without calling the specialist. | | [`skills/sop-runbook-builder/SKILL.md`](../skills/sop-runbook-builder/SKILL.md) |
| 06 | I measure how users actually experience IT—not just green SLA dashboards—and act on the top service gaps. | | [`skills/techqual-it-service-assessment/SKILL.md`](../skills/techqual-it-service-assessment/SKILL.md) · [`skills/miso-survey-it-library-assessment/SKILL.md`](../skills/miso-survey-it-library-assessment/SKILL.md) |
| 07 | Our ISO 27001 and audit evidence is captured continuously during daily operations, not rebuilt in panic before audit week. | | [`04-GOVERNANCE-AUDIT/iso27001-simplified.md`](../04-GOVERNANCE-AUDIT/iso27001-simplified.md) · [`skills/iso-27001-2022-isms/SKILL.md`](../skills/iso-27001-2022-isms/SKILL.md) |
| 08 | I hire for calm judgment and challenge vendor renewals, lock-in, and scope creep with written trade-offs instead of saying yes to everything. | | [`03-TEAM-CULTURE/hiring-for-calm.md`](../03-TEAM-CULTURE/hiring-for-calm.md) · [`05-UNWRITTEN-RULES/the-art-of-saying-no.md`](../05-UNWRITTEN-RULES/the-art-of-saying-no.md) · [`skills/vendor-contract-negotiation/SKILL.md`](../skills/vendor-contract-negotiation/SKILL.md) |
| 09 | I brief executives and stakeholders with clear decisions, risks, and options—building trust without playing office politics. | | [`05-UNWRITTEN-RULES/managing-politics.md`](../05-UNWRITTEN-RULES/managing-politics.md) · [`skills/executive-board-briefing/SKILL.md`](../skills/executive-board-briefing/SKILL.md) |

Copy the table, or print Exhibit 07, and write **Yes** or **No** beside each standard. Count only the unqualified Yes marks.

> **Scoring Your Diagnostic**
>
> * **0–3:** Stabilize the foundation first. Role clarity, change discipline, and visible load come before new process.
> * **4–6:** Lock in team cadence and governance. 1:1s, SOPs, service measurement, and continuous evidence turn a recovering team into a reliable one.
> * **7–9:** Sharpen executive leverage and mentor your leads. Brief decisions, defend capacity, and teach the next manager to run the same standard.

## Three Daily Manager Tools

The diagnostic shows where the system is thin. These three habits are how a manager spends the week.

### 1. 1:1s that buy 39.5 hours of aligned work
A 30-minute 1:1 is not a status meeting. The engineer owns the agenda. You listen, ask what else is on their mind, and leave with decisions. Those 30 minutes exist to align the other 39.5 hours of that person's week.

### 2. SBI feedback for hard conversations
When the work needs a hard conversation, use **Situation–Behavior–Impact**. Name the moment, the observable behavior, and the effect on the service or the team. Skip labels. Ask what they will do next.

### 3. Deliberate meetings
Every meeting needs four answers before it starts: **Purpose** (why we are here), **People** (who must decide or contribute), **Process** (how the time will run), and **Product** (the decision, note, or artifact that leaves the room). No agenda, no meeting.

## Related AI Skills
* [`skills/high-output-management/SKILL.md`](../skills/high-output-management/SKILL.md) — manage for team output, not personal busyness.
* [`skills/it-change-incident-discipline/SKILL.md`](../skills/it-change-incident-discipline/SKILL.md) — replace heroics with change and incident guardrails.

**Next Step →** [The Philosophy of Calm IT Operations](../01-FOUNDATION/it-ops-philosophy.md)

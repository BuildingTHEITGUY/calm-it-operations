---
name: Team Topologies
description: >-
  Organize IT and technology teams for fast flow using Skelton & Pais's "Team
  Topologies". Use when designing or reorganizing teams, clarifying ownership
  and team boundaries, reducing cross-team handoffs or bottlenecks, managing
  cognitive load, or setting up an internal platform or shared service.
---
# Team Topologies

A team-first approach to organization design from Matthew Skelton and Manuel Pais's *Team Topologies*: four fundamental team types, three interaction modes, and deliberate attention to Conway's law and team cognitive load. Use it to structure IT and engineering teams for fast flow of change — and to keep evolving them as systems and priorities shift.

## Core Principle

**The team is the unit of delivery, and organizations ship their communication structure.** Conway's law guarantees that system architecture mirrors how teams actually communicate, so team boundaries and interactions must be designed deliberately. Size each team's responsibilities to its cognitive load, align most teams to streams of business change, declare how teams interact, and treat the resulting topology as a living design that optimizes for fast flow.

## Scoring

**Goal: 10/10.** Rate org and team designs 0–10 against the principles below. Report the current score and the specific changes needed to reach 10/10.

- **9–10:** Stream-aligned teams own end-to-end slices sized to cognitive load; platform, enabling, and complicated-subsystem teams exist only to reduce that load; interaction modes are explicit and evolve deliberately.
- **7–8:** Mostly stream-aligned with a real platform, but some shared ownership, undeclared interaction modes, or one overloaded team.
- **5–6:** Team types named but boundaries cut by technology layer; collaboration unbounded; platform adoption mandated.
- **3–4:** Component teams everywhere; ticket-driven shared services; every change crosses several teams.
- **0–2:** Org ignores Conway's law: project-based staffing churn, "everyone talks to everyone", no notion of cognitive load.

## Framework

### 1. Conway's Law and the Inverse Conway Maneuver
- **Core concept:** Organizations produce designs that mirror their actual communication structure (chat, reviews, meetings), not the org chart. The inverse Conway maneuver shapes teams and communication paths so the target architecture becomes the natural outcome.
- **Key insights:**
  - Interfaces emerge where teams communicate; seams emerge where they don't.
  - "Everyone talks to everyone" produces tangled systems: unconstrained communication means unconstrained coupling.
  - A well-designed org needs *less* inter-team communication, not more — broad cross-team chatter signals wrong boundaries.
  - When target architecture and team structure conflict, the team structure wins.

### 2. The Four Fundamental Team Types
Reduce every team to one of four types:
- **Stream-aligned team (default):** Owns a flow of business or service change end to end. Most teams should be this type.
- **Enabling team:** Helps stream-aligned teams acquire missing capabilities, then disengages (time-boxed; measured by capabilities transferred, not tickets closed).
- **Complicated-subsystem team:** Encapsulates deep specialist knowledge behind a simple interface (only when genuine specialism requires it; most orgs need zero or one).
- **Platform team:** Provides a compelling internal product or self-service capability that reduces stream-aligned teams' cognitive load.

*Anti-patterns:* Shared-services ticket queues (bottlenecks), a "DevOps team" sitting between dev and ops (adds a third silo), and technology-layer component teams (every change crosses multiple teams).

### 3. The Three Interaction Modes
For every pair of interacting teams, choose and explicitly declare one mode:
- **Collaboration:** Two teams work closely together for discovery. Expensive and raises cognitive load — time-box it and limit each team to one active collaboration.
- **X-as-a-Service:** One team consumes what another provides over a clear, predictable interface with minimal coordination.
- **Facilitating:** One team coaches or helps another learn and improve, with an explicit exit criterion.

Modes should evolve deliberately: collaborate to discover an interface, then shift to X-as-a-Service once it stabilizes. Persistent friction is a signal that the boundary or mode needs to change.

### 4. Team Cognitive Load and Team-Sized Ownership
Match responsibilities to the team's cognitive capacity across three load types:
- **Intrinsic:** Skills and technology the work inherently requires.
- **Extraneous:** Delivery mechanics, tooling, environments, and process friction (cheapest to remove via templates, automation, and paved roads).
- **Germane:** Value-adding domain thinking (protect capacity for this).

**Heuristics:**
- Measure domains, not headcount: at most one complicated domain per team (or two to three simple ones); never split one complicated domain across teams.
- Publish a **Team API** (owners, docs, on-call, channels, request path, working agreements) so others can interact without constant meetings.
- Prefer long-lived teams (~5–9 people) and flow work to teams instead of disbanding teams after projects.

### 5. Fracture Planes (Splitting Ownership)
Split systems and services along natural seams so each piece has a single clear owner:
- Default to **business domain** (what changes together for users).
- Use other planes only for a concrete forcing reason: regulatory compliance, change cadence, risk, performance isolation, location/timezone, or user personas.
- Technology layer (frontend/backend/DBA) is usually the worst plane because every change requires handoffs.
- Code or services owned by three teams are owned by no one — assign one owner, extract to a platform, or run as inner source with a steward.

### 6. Platform as a Product and Sensing/Evolving
- Start with the **Thinnest Viable Platform (TVP)** — even a curated wiki page of vetted services and standards — and build tooling only where curation stops being enough.
- Treat internal teams as customers: gather feedback, publish a roadmap and SLAs, and keep adoption compelling rather than mandated.
- Review team boundaries and interaction modes every few quarters using friction, wait times, shadow tools, and on-call pain as sensing signals.

## Quick Diagnostic

| Question | If No | Action |
|----------|-------|--------|
| Can each stream-aligned team deliver typical changes without handoffs? | Flow is blocked by queues between teams | Realign teams to end-to-end slices of change |
| Is every team clearly one of the four types? | Ambiguous charters accumulate orphaned work | Classify each team; convert or dissolve misfits |
| Is the interaction mode declared for each pair of dependent teams? | Friction from mismatched expectations | Declare collaboration, X-as-a-Service, or facilitating |
| Is each team's domain count within cognitive-load limits? | Thrash, shallow ownership, slow delivery | Reassign domains; max one complicated domain per team |
| Do service/system boundaries match team boundaries? | Conway misalignment and shared ownership | Re-split along fracture planes; one owner per artifact |
| Is the platform reducing load and run like a product? | Bureaucracy or shadow tools | Refocus on Thinnest Viable Platform and internal UX |
| Are enabling engagements time-boxed with exit criteria? | Permanent dependency replaces learning | Set end dates and capability-transfer goals |
| Is there a cadence to sense and evolve the topology? | Design rots as priorities shift | Quarterly review of wait times, friction, and on-call load |

## How to Apply This Skill
1. Map the user's current teams, services/domains, and recurring handoffs or bottlenecks.
2. Score the current setup (0–10) using the Quick Diagnostic.
3. Recommend concrete changes: team types, ownership boundaries, cognitive-load reductions, and explicit interaction modes.
4. Keep recommendations practical and sized to the actual team headcount (avoid over-splitting small teams).

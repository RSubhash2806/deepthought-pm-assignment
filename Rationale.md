# Design Rationale — Leadership Portfolio Redesign
**DeepThought Product Management Internship**
Candidate: Subhash R · Submission: May 2026

---

## The Problem in One Line

The Leadership Portfolio looks like a dashboard. Dashboards are for monitoring. This document is a career artifact — something an employee should be proud to show a mentor. Those are different things, and they require different design thinking.

---

## Design Goals

Three goals, in order of priority:

1. **Transform the artifact** — from a monitoring report the employee is anxious about, into a career document they experience as evidence of their growth.
2. **Make the signal immediately legible** — the employee should know how they did this month in three seconds, without counting metric widgets.
3. **Preserve data integrity** — every number maps to a verified backend field. The design does not paper over misses or gaps.

These goals exist in productive tension. A portfolio optimised purely for pride would hide misses. A dashboard optimised purely for data would surface everything with equal weight and no interpretation. The design resolves this tension by separating the narrative layer (interpretation and framing) from the data layer (integrity and verifiability). The narrative leads. The data supports. Neither hides the other.

---

## Key Design Decisions

### 1. Signal as sentence, not score ring

The composite score (71/100) is present in the hero section but is not the primary signal. The primary signal is a generated sentence with an adjective and a causal explanation:

> *"Strongest month since joining — composite score climbed 7 points, driven by a breakthrough in Facility 3 batch validation. Tracking ahead of V3 schedule."*

**Why:** A number without context is ambiguous. 71 could be excellent or disappointing depending on trajectory, level, and month. The sentence provides the trajectory (from 64) and the cause (batch validation breakthrough) in the same visual moment as the number. Score rings were rejected because they turn a nuanced month into a circular leaderboard metric that invites comparison and anxiety. The delta (+7) communicates the same directional information without the ring's invitation to obsess.

**Tradeoff:** The sentence requires a functioning server-side narrative generator. If the narrative is null or low quality, the hero section degrades. The design accepts this dependency because it produces a meaningfully better experience when the narrative is good — which it should be, given that narrative generation is a core PDGMS feature.

---

### 2. Three-layer progressive disclosure

The page is structured in three reading depths:

| Layer | Time | Content |
|---|---|---|
| Signal | 3 seconds | Identity bar + hero sentence + composite score + pace |
| Story | 60 seconds | Contribution narrative + Capability narrative + KPI summary |
| Evidence | On demand | Full deliverable list, constraint log, capability bars, career runway detail |

**Why:** Most readers scan the signal. A smaller number read the narratives. An even smaller number (supervisors, HR) drill into the evidence. Forcing all three layers into full view creates cognitive overload. Hiding any layer removes transparency. Progressive disclosure respects both constraints without compromise.

**Tradeoff:** The collapsed constraint section means a first-time reader (mentor, future employer) won't see obstacle details by default. This is intentional — they should understand contribution and trajectory before making sense of operational obstacles. The summary stats (8 logged · 5 resolved · 63%) are always visible even when the body is collapsed, preserving the signal.

---

### 3. Constraints renamed and reframed

The section titled "Constraints" in the data model becomes **"What I Navigated"** in the display layer.

**Why:** This is not a cosmetic rename. "Constraints" is a database term that positions the employee as a passive victim of system failures. "What I Navigated" positions the same data as evidence of professional self-awareness — the employee documented obstacles, resolved 63% of them, and is being transparent about what remains open. The data is identical. The author's relationship to the data changes.

Supporting decisions:
- Resolved constraints listed first — lead with what was accomplished
- Descriptive prose instead of ticket IDs — career document, not Jira queue
- Resolution rate as a headline stat — 63% resolved is a capability signal
- Open constraints present but not alarmed — evidence of honest documentation, not failure

---

## Design Challenge Positions

### Challenge 1: The Signal
**Position: Human sentence + delta. No score rings.**

Score rings encourage obsessive metric comparison. A sentence communicates a month — what happened, why it happened, and where it's headed. A ring at 71/100 means nothing to a mentor who has never seen PDGMS. A sentence is self-contained.

### Challenge 2: Story vs Data Ordering
**Position: Narrative leads every section. Numbers embedded in the narrative.**

The Experiment 2 finding ("supervisors wanted numbers first") is resolved without flipping the order. Numbers are front-loaded inside the narrative paragraph itself — "Hit 3 of 5 program targets" opens the KPI narrative. The supervisor gets the number in the first sentence. The employee gets the story. One layout serves both audiences.

### Challenge 3: Six Sections — Too Many?
**Position: All 6 sections present, not all equally expanded by default.**

Removing sections breaks data model integrity. Merging Executive Summary with Career Trajectory loses the emotional pacing — the signal at the top and the trajectory close at the bottom serve distinct psychological functions. The solution is selective default state: Contribution, Capability, and Career Trajectory are always fully expanded. KPI Impact shows as a compact table. Constraints shows summary stats with body collapsed. The document reads in 60 seconds by default and is fully transparent on demand.

### Challenge 4: The Constraint Section
**Position: Professional candor framing. Lead with resolved. No internal terminology.**

See Key Decision 3 above.

### Challenge 5: Portability and Identity
**Position: No internal jargon in display text. UID always prominent.**

All PDGMS-internal terminology is replaced in the display layer:
- IP Commits → Original Work
- QA Pending → Awaiting Review
- Rituals → Engagement
- Axis scores → plain English labels (Delivery, Framework Thinking, Process Adoption)

V-level labels (V1, V2, V3) are kept because they are generic enough to be self-explanatory in context. The UID is prominent in the header — it is the permanence mechanism and the employee's proof of work outside the organization.

---

## Tradeoffs Made

**Single audience vs. dual audience.** The portfolio has two primary readers with different needs: the employee (wants story and pride) and the supervisor (wants numbers quickly). The design serves both by embedding numbers inside narratives rather than choosing one order. A future "reviewer mode" toggle that leads with summary stats would solve this more cleanly — the current design is the right tradeoff for a read-only artifact whose primary audience is the employee.

**Completeness vs. readability.** Showing all 20 deliverables, all 7 IP commits, all 8 constraints, and all 5 KPIs simultaneously makes the page exhaustive and unreadable. The design surfaces the most significant items in each section and collapses the rest behind disclosure controls. Some information loss in the default view is accepted in exchange for a document that communicates coherently in 60 seconds.

**Dark theme vs. accessibility.** The dark theme communicates "premium career artifact" rather than "enterprise HR form." The tradeoff is brightness context — mentors and HR staff reading on corporate laptops in bright environments. The correct production answer is a light mode toggle. All colors are CSS variables, so a light theme is a single stylesheet swap. Dark was chosen for this submission to demonstrate design conviction and differentiate from the generic HRIS aesthetic.

---

## Assumptions

- The server-generated narrative paragraphs are first-class content — the design treats them as the primary story layer, not supporting footnotes. If narrative quality is low, the design degrades.
- The employee is the primary reader, the supervisor is secondary. This is supported by the assignment framing but would need validation in user research.
- The V3 threshold marker is represented at 60 in the prototype. The actual implementation should pull `axisGapItem.required` per axis from the employee's career ladder — the data model supports this; the prototype uses a representative value from the mock data.
- No avatar or photo. The portfolio is a narrative artifact, not a social profile. An avatar adds nothing to a career document and creates unnecessary data dependency on a profile image service.

---

## What I Would Do Differently With More Time

1. **Reviewer mode toggle** — same data, numbers leading instead of narrative, solving the dual-audience problem without compromising the primary artifact.
2. **Month-over-month sparklines** alongside each capability bar — the data model supports multi-month snapshot history (`CareerRunrateSnapshotEnriched`); the current design shows one month's scores only.
3. **Shareable public link** — a stripped version with organizational jargon removed, serving the portability use case for employees who have left the organization.
4. **Mobile layout** — the current design is desktop-first. The reading context (between meetings, on a phone) warrants a responsive recomposition.
5. **Dynamic threshold markers** — per-axis V3 thresholds pulled from `AxisGapItem.required` instead of the hardcoded representative value used in the prototype.

---

## Data Fidelity

Every value in the prototype maps to a real field in `data-model.ts` and `mock-portfolio-data.json`:

| UI Element | Backend Field |
|---|---|
| Composite score (71) | `CareerRunrateSnapshotEnriched.compositeScore` |
| Score delta (+7) | `CareerRunrateSnapshotEnriched.delta` |
| Current level (V2) | `CareerRunrateData.currentLevel` |
| Pace status (Ahead) | `TrajectoryDelta.direction` |
| Projected V3 date (Feb 2027) | `CareerRunrateData.projectedDate` |
| Deliverables (16/20) | `DeliverableSummary.completed` / `.total` |
| IP commits (7 items) | `IPSummary.totalCommits` |
| Capability bar scores | `AxisScores` (deliveryRate, ipScore, frameworkScore, processScore, ritualScore) |
| KPI actuals vs targets | `MonthlyKPICommit.personalContribution` vs `.target` |
| Constraint counts (8/5) | `MonthlyConstraintSummary.totalConstraints` / `.resolved` |
| Constraint types | `MonthlyConstraintSummary.byType` |
| Career runway nodes | `RunwayNode` array (achieved / current / projected / future) |
| Gap to V3 (per axis) | `AxisGapItem.gap` / `.required` |

---

*Prototype: `deepthought-leadership-portfolio-redesign.html` — open in any browser.*
*Portfolio UID: PDGMS-EMP-00512 · PF-2026-03-00512*

# Roadmap — [Project name]

<!-- Prepare ROADMAP.md after architecture approval. Use confirmed information, preserve existing IDs and evidence, and leave individual tasks in tasks.md. -->

**Revision** [Version and date]  
**Status** Draft  
**Approval** [Pending approval of this roadmap and development order]  
**Sources** Project requirements `PRD.md` · Modules `prd/` · Architecture `ARCHITECTURE.md`

<!-- These paths are relative to the generated document. Link each confirmed source when drafting. Use the actual path for an existing project. -->

## Core objective

**Smallest Useful Outcome** — [Describe the first complete result a user can achieve. Link its approved requirements and success measures.]

**Delivery order** — [Explain how the first milestone delivers that outcome and what later milestones add. State key constraints and exclusions. Keep approved later work visible.]

## Progress at a glance

**Milestones completed** — [Completed count] of [approved total]  
**Features verified** — [Verified count] of [required total]  
**Features integrated** — [Integrated count] of [required total]  
**Verified outcomes** — [List the completed milestone IDs and the results demonstrated. Link each to its evidence. If none, say so.]

Count each required feature ID once per measure across the project, even if several milestones use it. Include blocked and deferred requirements in the total until an approved scope change removes them. Exclude optional ideas. Report counts and demonstrated outcomes without an overall completion percentage.

- **Verified** means the current feature revision has passed independent verification. Include merged features with valid verification evidence.
- **Integrated** means the feature is present in the agreed integration branch. Confirm the actual target and revision. A merge into a module branch alone is insufficient. If the agreed workflow uses no Git, cite the exact integrated snapshot and the combined check. Never claim a Git merge without evidence.

The counts overlap. Never add them together. Exclude stale evidence from the current counts. Reopen affected milestones if required evidence no longer holds. Preserve earlier results and the exact revision they covered.

## Module overview

| Module | Responsibility | Contributes to |
| --- | --- | --- |
| [Name and link to module PRD] | [Brief purpose] | [Milestone IDs] |

## Milestones

<!-- Repeat this block for each milestone. Preserve IDs when reordering. A milestone may span modules. -->

### M1 — [User outcome]

- **Scope.** [Who can do what? State the boundaries and what can wait.]
- **Included features.** [Reference feature IDs from the register. Explain what each participating module needs to provide.]
- **Prerequisites.** [Prior milestones or conditions, including the first unmet dependency.]
- **Demonstration.** [Give short steps from the starting state to the expected visible result.]
- **Required checks.** [Link applicable project-wide requirements, quality and safety checks, the full automated suite and the end-to-end journey.]

| Milestone progress | Result | Evidence or next check |
| --- | --- | --- |
| Required features verified | [Count] of [total] | [Feature IDs and verification references] |
| Required features integrated | [Count] of [total] | [Target branch and integration evidence] |
| End-to-end journey | [Passed / Failed / Blocked / Not run] | [Observed result and evidence] |
| Full automated suite and required quality checks | [Passed / Failed / Blocked / Not run] | [Results and evidence. If no suite exists, record that and list any approved alternative separately.] |
| Milestone status | [Pending / In progress / Blocked / Complete] | [Demonstrated outcome or remaining work] |

<!-- Count only distinct required IDs for this milestone. Keep it open until every required feature is verified and integrated, the journey and required checks pass together, and evidence is recorded. An approved substitute must pass before it can satisfy the corresponding requirement. Report a failed check even if every feature has been merged. -->

## Feature register

<!-- Repeat once per approved feature in development order. Reference its ID wherever reused. Create detailed feature records only when the feature is selected. -->

### [Feature ID] — [Name]

| Field | Record |
| --- | --- |
| Purpose and boundary | [User-visible result and exclusions] |
| Module | [One owning module and its PRD link] |
| Requirements | [Module and project IDs, including applicable quality requirements] |
| Milestone and scope | [Milestone ID and approved First version or Later scope] |
| Order and priority | [Place in the sequence and why it matters] |
| Dependencies | [Direct prerequisite IDs and what each supplies. Mention other modules affected by implementation.] |
| Status and blocker | [Latest confirmed stage and any linked blocker] |
| Evidence | [Intended feature path, link when available, approvals, verification report and actual integration target] |

<!-- Follow the project's status vocabulary. Default stages are Pending, Interviewing, Specification approved, Plan approved, Tasks approved, In development, Under verification, Verified and Merged. For Blocked or Deferred, retain the previous stage and resumption condition. A merge into a module branch alone does not count as integration into develop. -->

## Blockers and next action

| Affected ID | Blocker or required correction | Resume when | Return point |
| --- | --- | --- | --- |
| [Feature or milestone] | [Evidence and impact] | [Decision, dependency or check] | [Task ID or unfinished step] |

**Next eligible feature** — [Recommend one ID and explain why it is ready. If blocked, identify the first unmet dependency and any independent work the user can choose. Wait for the assignment.]

## Future improvements

| ID | Improvement | Module | Benefit | Reason deferred |
| --- | --- | --- | --- | --- |
| [FI-001] | [Optional idea] | [Name] | [Expected value] | [Why it can wait] |

<!-- Review relevant suggestions after each milestone. Leave optional ideas deferred unless the user approves a change. Link a promoted idea to its new feature or task. Never include required work here. -->

## Revision history and approval

| Revision | Date | Change and reason | Affected IDs | Approval |
| --- | --- | --- | --- | --- |
| [Version] | [Date] | [Summary] | [IDs] | [Pending or confirmed approval and date] |

<!-- Before approval, map every approved requirement to a feature or milestone-wide check. Flag gaps, missing or duplicate IDs, dependency cycles and prerequisites scheduled too late. Obtain approval before changing scope or order. Update routine progress from evidence without changing the revision number. -->

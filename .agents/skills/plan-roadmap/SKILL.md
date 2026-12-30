---
name: plan-roadmap
description: Create, review or update ROADMAP.md for a new or existing project. Plan around demonstrable milestones, link approved requirements to features, order dependencies, track progress and separate optional ideas from required work. Use after architecture approval or when priorities, scope, blockers or verified progress change.
---

# Plan the roadmap

Use **milestone-based development by default**. A milestone describes something a user can accomplish and the evidence that will show it works. A module owns part of the work. A feature is a distinct capability. A milestone can span several modules, and one module can contribute to several milestones.

## 1. Establish the baseline

- Read `AGENTS.md`, `research/SESSION.md`, `PRD.md`, the relevant module PRDs in `prd/`, `ARCHITECTURE.md` and any existing `ROADMAP.md`. Check approval of requirements and architecture before setting the roadmap baseline. Consult decisions, feature records and code only where needed.
- State the core user outcome, required capabilities, exclusions, constraints and success measures. Preserve approved scope. If a prerequisite or objective is unclear, flag it and ask one focused question with a recommendation and reason. Keep uncertain items visibly unresolved.
- On an existing project, retain IDs and completed work. Check the current branch, feature records, test reports and integration evidence before changing status. Identify discrepancies. A file's existence alone cannot establish completion or approval.
- Use `templates/roadmap-template.md` to create or revise `ROADMAP.md` at the project root. Keep a version, date, approval status, core objective, module overview, milestones, feature register, blockers, future improvements and revision history. If the template is missing, offer an outline for review.

## 2. Propose milestones around working outcomes

1. Start with the smallest useful journey that demonstrates the project's central value from beginning to end. Include the minimum work each participating module must deliver and all mandatory quality, privacy and safety constraints.
2. Sequence the remaining approved outcomes. Each milestone should add a capability the user can demonstrate or verify. Tie any necessary groundwork to the outcome it enables. Do not wait to perfect an entire module before integrating it with another.
3. Give each milestone a stable ID, user outcome, included feature IDs, prerequisites, explicit boundaries, demonstration steps, expected result and required evidence. Identify the first unfinished dependency. Avoid invented dates or percentages.
4. Map every approved requirement to one or more features or a milestone-wide check. Show gaps and conflicts. A feature postponed to a later milestone stays required until the user approves a scope change.
5. Explain why the proposed order advances the core objective. Request approval of milestone boundaries and the development order before treating them as the baseline.

## 3. Keep one feature register

Record each feature once. Include its unique ID, name and purpose, owning module, other affected modules, linked requirement IDs, boundary, milestone, priority, development order, direct dependencies, status, blockers and evidence. Record its intended path under `specs/<module>/<ID>-<feature>/` without creating the folder early. Link the folder once it exists. Leave individual tasks in `tasks.md`.

- Follow the project's ID convention, such as `AU-001`. Never renumber existing features when reordering. Reference a shared feature by ID wherever it is reused. Keep earlier IDs traceable after a split or replacement.
- A dependency is something the feature needs to work. Explain what the prerequisite supplies. Distinguish it from a preferred order. Check for missing IDs, self-dependencies, cycles and prerequisites scheduled too late. Resolve real conflicts with the user.
- Prioritize what unlocks the current milestone. If an optional idea becomes a genuine prerequisite, show evidence and seek approval to revise scope and order. Never silently promote an idea.
- Recommend one next eligible feature. When blocked, name the blocker and suggest independent approved work if any exists. Let the user decide whether to switch.

### Example for a complaint system

Assume these outcomes have been approved for this example. Use the actual project's requirements when creating a roadmap.

| Order | Milestone | Feature | Owner | Requires | Result |
| --- | --- | --- | --- | --- | --- |
| 1 | M1 | CI-001 | Citizen portal | None | A citizen files a complaint and receives a tracking ID. |
| 2 | M1 | RV-001 | Review desk | CI-001 | A reviewer assigns the complaint to an authority. |
| 3 | M1 | CI-002 | Citizen portal | RV-001 | The citizen sees the assigned authority using the tracking ID. |
| 4 | M2 | RV-002 | Review desk | RV-001 | A reviewer sees the time an assigned complaint has waited for acknowledgement. |

**M1 completion check.** File a complaint, assign it and reopen it using the same ID. Confirm the citizen sees the authority selected by the reviewer. Record the outcome and evidence. A monthly trend chart can stay under Future improvements if it is outside approved scope.

## 4. Update status from evidence

Follow the existing status vocabulary. Keep approval, implementation, verification and integration distinct.

| Feature status | Evidence needed |
| --- | --- |
| Pending / Interviewing | The feature is planned or its interview has started. |
| Specification approved / Plan approved / Tasks approved | The user approved the corresponding revision of `spec.md`, `plan.md` or `tasks.md`. Record the latest completed stage. |
| In development | Work on an approved task has begun. |
| Under verification / Verified | A fresh review has started or `verification.md` shows that all required checks passed. Keep failures visible until corrected and reverified. |
| Merged | Confirm the reviewed revision reached the agreed integration branch (normally `develop`). A module branch alone is an intermediate step. With an agreed non-Git workflow, record integration evidence for the exact snapshot separately and do not label it Merged. Preserve verification evidence separately. |
| Blocked / Deferred | Record the previous stage, reason, dependency or approval, and condition for resuming. |

Close a milestone only after its required features are independently verified and integrated, the agreed journey and quality checks pass together, and evidence is recorded. Report failures, skipped checks and approval gaps honestly. Passing isolated feature tests alone is insufficient. Do not equate the first working milestone with completion of the entire project.

## 5. Control changes and return to the objective

Ask **“What agreed outcome fails if this change waits?”** Use **Change management and scope control** in `AGENTS.md`. Assess design impact with `design-architecture` when relevant.

- **Current blocker or serious risk.** Pause affected work. Show the evidence, smallest safe correction and check that will prove it worked. Seek approval before changing scope. Checkpoint the original task ID and exact return point. Keep separate blockers in approved corrective tasks. For failures within the active task, use `systematic-debugging`. Return to the interrupted assignment after the applicable checks in `AGENTS.md` pass.
- **Required later.** Keep a confirmed defect or unmet requirement linked to its owning feature. Identify the milestone it must precede. Continue independent work. Never hide a failed requirement in the optional list.
- **Future improvements.** Use the **Future improvements** fields in `AGENTS.md`. Transfer earlier suggestions from discovery or handoff once, with their reason for deferral. Keep it outside the current completion checks. Reconsider it when the user asks, at an agreed review point or when new evidence changes its impact. Leave settled work closed when there is no new reason to reopen it.

Check any new dependency uncovered during a correction against the same rule. Present genuine dependency chains together. Stop when the agreed outcome is restored and verified. Do not add unrelated cleanup.

## 6. Review and hand off

For an evidence-only status update, update just the affected entries, blockers and counts. Preserve the approved order and revision. If a change invalidates evidence, flag it. Exclude stale results from current counts and reopen any affected milestone until the required checks pass again.

For a new roadmap or a change to commitments, present the proposed roadmap or revision, coverage gaps, sequencing decisions and affected milestones. Follow `write-requirements` for changed requirements. Preserve the approved baseline until the user accepts the change. Apply only authorized status updates and record evidence. Keep the revision history concise.

Follow `handoff` at meaningful checkpoints and before the closing reply. Save the active milestone, unfinished check, feature ID, pending approval, return point and exact next action in `research/SESSION.md`. Keep one `research/SESSION-LOG.md` entry per closed session. If read-only, give the proposed update in chat and identify unsaved work.

Stop after the assigned planning or review work. Roadmap approval does not authorize a feature interview, coding or publication. Obtain separate explicit permission for each commit, push and merge.

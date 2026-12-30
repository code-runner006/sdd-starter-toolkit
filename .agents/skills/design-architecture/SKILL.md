---
name: design-architecture
description: Design a new project's architecture or review and revise an existing system. Use after the module requirements are agreed, during a project technical interview or when a proposed change affects another module. Trace the core user journey, distinguish observed behaviour from proposals and prepare ARCHITECTURE.md for approval.
---

# Design architecture

Choose the simplest design that meets the approved project goals, quality requirements and constraints. Aim for a working user journey across modules early. Keep the scope of this assignment clear. Do not implement changes during an architecture session.

## 1. Establish the objective

1. Read `AGENTS.md` and `research/SESSION.md` first. Use relevant sections of `PRD.md`, approved module documents in `prd/`, `research/DECISIONS.md`, and any existing `ARCHITECTURE.md`. Check `ROADMAP.md` and affected feature specifications if available. Preserve local work.
2. State the primary user, the action they need to complete and the observable result. Identify the approved requirements, constraints and evidence that will show the result works. Distinguish the first useful milestone from the remaining approved scope.
3. If the core outcome is unclear, ask one question with a recommendation and a reason. Never choose a smaller scope on the user's behalf. If documents are missing, label any assumptions and explain which decisions require confirmation.
4. Choose the appropriate path below. For a new module in an existing system, inspect the current system first and design only the missing part.

## 2. Choose the design path

### New project

- Confirm that the project and module requirements and ownership boundaries are approved. Identify gaps or overlaps for review before committing to a design.
- Walk through one core journey, from user action to visible result. Identify the minimum responsibilities each module must fulfil, the information exchanged and the most important failure paths. Include required quality and safety controls from the start.
- Compare feasible designs against the same needs. Consider costs, team experience, deadlines, deployment, reliability and maintenance. Recommend one option and explain its main drawback. Add a service, abstraction or dependency only when a concrete requirement justifies it.
- Explain how the modules can be checked together early. Leave feature ordering to the roadmap and feature-level implementation details to `plan.md`.

### Existing project

- Check the current branch and uncommitted changes when available. Inspect relevant entry points, module interfaces, data storage, configuration, tests and documentation. Trace one real path through the system. Cite evidence by project-relative path and symbol. Mark anything unverified.
- Separate **observed behaviour**, **approved expectations** and **proposed changes**. Report contradictions explicitly. Describe the current design even if no architecture document exists. Do not assume undocumented behaviour was approved.
- Preserve working behaviour and interfaces where practical. Include keeping the present design as an option. For each proposed change, identify the specific problem, affected users and modules, evidence, compatibility risks, migration needs, verification and how to recover if it fails.
- Honour the review scope. For a read-only assessment, give findings in chat. Leave files untouched. Recommend keeping the current architecture if it meets the objective and there is no justified reason to change it.

## 3. Decide when to revisit completed work

Before reopening a module, answer **“What agreed result would fail if we left this unchanged until the next milestone?”** Cite the requirement, failing example, dependency or credible risk. Check the answer against the actual project.

| Finding | Action |
| --- | --- |
| The current objective is blocked, or there is a serious risk such as data loss or unauthorized access | Flag the affected work immediately. Explain the smallest safe correction, its impact and the check that would prove it is sufficient. Seek approval before changing scope or starting a separate correction. |
| A confirmed requirement or defect needs attention but does not block the current work | Keep it visible as required work. Link it to the affected requirement and identify when it must be resolved. Continue independent work. Never mark a failing requirement as verified. |
| An improvement would be useful, but the agreed outcome and quality checks still hold | Record it once under **Future improvements** in `ROADMAP.md` when authorized. Use the fields in `AGENTS.md`, including the reason for deferral. Continue the current assignment without asking about every optional idea. |

If no roadmap exists or edits are restricted, leave a brief proposal in the permitted handoff or chat. Do not create a new tracking file. Avoid duplicate suggestions. Review optional ideas at an agreed milestone, when new evidence changes their impact, or when the user asks. Adding an idea to the list never approves implementation.

For an approved interruption, checkpoint the original task ID, exact return point, unresolved check and proposed fix. Keep each implementation task in its own chat. During verification, report issues and leave fixes to a separate task. If a correction exposes another proposed redesign, apply the same test again. Show any genuine chain of dependencies together before expanding the work. Once the original check passes and affected behaviour is verified, stop the correction and hand back the original task. Never turn optional polish into a new completion condition.

**Example.** A citizen must see how long a complaint has waited. If the submission module omits the filing time, tracking cannot meet that requirement. Propose recording the time and verifying the elapsed duration. A new chart showing monthly trends can wait if it lies outside approved scope. Return to complaint tracking after the time check passes.

## 4. Resolve decisions and write the design

Use `project-interview` for unresolved technical decisions. Ask one question at a time, explain the options in plain English and include a recommendation with a reason. Reuse settled decisions. Follow `research` for factual checks. Obtain approval for detailed research unless already requested and separate approval for any background agent. Respect free-only constraints.

Use the approved `research/notes/project-technical-interview.md` when drafting the design. Keep the interview and architecture review in the same chat when assigned. For an existing system, retain the evidence for the current design and distinguish any proposed future design. Obtain separate approval for the document.

Use `templates/architecture-template.md` for `ARCHITECTURE.md`. Follow the template's metadata and revision history. Cover only applicable topics.

- **Overview and diagram.** Always include one overall architecture diagram. Add another only when complexity warrants it. Show the core journey, modules, external systems, data movement and trust boundaries. Label existing and proposed elements clearly.
- **Technology choices.** Explain the rationale, alternatives, trade-offs, cost limits and assumptions. Reference significant approved decisions by ID.
- **Module responsibilities.** State what each module owns, what it exposes and what other modules can rely on. Describe inputs, outputs, dependencies and error handling.
- **Data and interfaces.** Identify data ownership, persistence, access rules, API contracts and any migration or compatibility needs. Avoid unnecessary databases or APIs.
- **Security and privacy.** Address sensitive data, validation, permissions, secrets and recovery where relevant.
- **Delivery and checks.** Document the folder structure, conventions, deployment, integration tests, failure cases and how to verify the core journey against approved requirements. Link to existing tests where relevant.

## 5. Review and stop

Trace the proposed design through the core journey and a relevant failure case. Check that the diagram, responsibilities and data flow agree. Flag uncovered requirements, conflicting owners, circular dependencies, hidden costs and unresolved risks. Distinguish a design walkthrough from tests actually executed.

Present a draft or the proposed changes to the approved version. Show the affected files and decisions. Seek approval for that specific revision before replacing approved material. Follow `write-requirements` for any approved scope revision. Keep optional ideas separate. Never publish, commit, push or merge without separate explicit permission for each action.

Use `handoff` at meaningful checkpoints, before waiting for approval and before the closing reply. Preserve the core objective, decision status, deferred items, evidence and exact next action in `research/SESSION.md`. Keep one `research/SESSION-LOG.md` entry per closed session. Stop at the agreed boundary. Leave roadmap creation and implementation for their own assignments.

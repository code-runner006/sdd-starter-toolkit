---
name: create-tasks
description: Turn one feature's approved specification and plan into a reviewable tasks.md. Use behaviour-based task breakdown by default. Map each outcome to acceptance criteria, checks, dependencies and protected behaviour. Use for initial breakdown, approved revisions, separate blockers or corrective work after verification. Stop before implementation.
---

# Create tasks for one feature

Plan one observable outcome per task, small enough for a fresh chat. Keep the change, its tests and its evidence together. A different agent should be able to pick up the task from the project files.

## 1. Confirm the inputs

- Read `AGENTS.md` and `research/SESSION.md`. Use `ROADMAP.md` to identify the feature, milestone, prerequisites and feature folder. Respect the current branch and preserve existing work.
- Read the approved revisions of `spec.md` and `plan.md` in `specs/<module>/<ID>-<feature>/`. Inspect any existing `tasks.md` and only the relevant architecture sections, decisions, code and test conventions. For corrective work, trace the reported finding in `verification.md` or a pre-review blocker recorded in the originating `tasks.md`.
- Check the plan's **What Must Remain Unchanged** section. If it is missing, empty, generic or conflicts with a planned change, return the issue to `plan-feature`. Do not invent permission to cross a boundary.
- Flag missing approvals, conflicting requirements or obsolete inputs. Clarify genuine gaps one question at a time with a recommendation and reason. Skip a new interview for settled choices. Obtain approval of any affected source revision before treating the breakdown as ready.
- Use `templates/tasks-template.md` for the feature's `tasks.md`. If edits are restricted, present the proposed breakdown in chat and identify unsaved work.

## 2. Split by behaviour

1. List the observable results required by the acceptance criteria, including approved failure cases. Start with the smallest useful outcome that advances the milestone.
2. Group the necessary interface, logic, data and test changes for that outcome together. Specify a starting condition, an action and an expected result. A task should be checkable as soon as its stated prerequisites are met.
3. Split oversized work at a boundary where each smaller outcome can be verified. Combine fragments that cannot be meaningfully checked alone. Keep security and data integrity intact at every step.
4. Use a separate foundation task only when it unlocks dependent work and has its own objective check. Record why it must come first and which tasks need it. Avoid standalone setup, cleanup or testing tasks that belong with a behaviour.
5. Keep one implementation task per chat and one proposed commit per successful task when using Git. If interrupted, resume the same ID and its unfinished checks in the next chat. Never silently split an approved task or take on a second one.
6. Keep the final, independent feature verification in a fresh review-only chat. Every implementation task still includes its own tests.

### Example

Assume an approved complaint timeline specification with three criteria. The existing portal already checks ownership.

| Task | Outcome and check | Criteria | Depends on |
| --- | --- | --- | --- |
| CT-001-T01 | An owner opening a complaint with one update sees that update. A different citizen cannot view it. | AC-01 | None |
| CT-001-T02 | An owner opening a complaint with no updates sees the approved empty message. The ownership check still holds. | AC-02 | CT-001-T01 |
| CT-001-T03 | An owner opening a complaint with several updates sees the newest first, even when records arrive out of order. The ownership check still holds. | AC-03 | CT-001-T01 |

Both later tasks use the timeline established in T01. T03 can follow T02 in the suggested order without depending on it. Adapt the breakdown to the actual specification and plan.

## 3. Write each task

- Use a stable, unique ID such as `AU-001-T01`. Include a descriptive title, status, outcome, relevant acceptance IDs, approved plan references and direct prerequisites. Explain what each dependency supplies. Distinguish preferred order from required order.
- Name the files or bounded areas that may change, the relevant functions or interfaces and the minimum implementation steps. Link to shared instructions. Keep unrelated work outside the task.
- Carry forward the relevant protected behaviour, why it matters and a check for preserving it. A shared file may contain both editable and protected sections. If a restriction must change, pause and request a justified plan revision.
- Describe the test input, expected result and how to check it. For testable changes, plan a failing test first, the smallest change that passes it, then any necessary in-scope cleanup with tests rerun. Base expected values on approved examples or requirements. If automation is impractical, explain why and give reproducible manual steps.
- State completion conditions and expected evidence. Distinguish planned checks from observed results. Leave evidence pending until execution. If a required check fails or cannot run, record the reason and keep the task open.

## 4. Check the entire breakdown

- Map each approved acceptance criterion to at least one task and check. Verify the reverse link from every task to a requirement, approved prerequisite or recorded defect. Assign every protected item to a check. Track each cross-task interaction that requires later feature verification.
- Confirm all IDs exist and each dependency precedes its dependent task. Reject duplicate IDs, missing prerequisites, self-dependencies and cycles. Identify the first eligible task and any work blocked by external dependencies.
- Check that each task fits one chat, can be verified independently after prerequisites, and leaves the system in a safe state. Confirm file permissions, required tests and exclusions agree with the approved plan.
- Keep optional improvements under **Future improvements** in `ROADMAP.md` when authorized. For a genuine blocker, preserve the original task and return point. Propose the smallest safe correction. For a review defect or distinct blocker, propose a separately approved corrective task in the owning feature. Link the source feature and finding or task ID. Specify the rechecks needed before returning. Leave execution to the assigned implementation and review chats. An unexpected failure within the current task follows `systematic-debugging` under that same task ID. Never change the specification just to make a failure disappear.

## 5. Request approval and stop

Present the complete draft, dependency order, coverage, exceptions and remaining blockers. Request explicit approval for that exact revision. When revising, preserve completed IDs, recorded results and approvals. Show the affected tasks and obtain approval for the revised breakdown before implementing it. Keep superseded IDs traceable.

After approval, use `plan-roadmap` for an authorized **Tasks approved** update. Use `handoff` for checkpoints and before the closing reply. Save the task-list revision, pending approval or first eligible ID, constraints and copyable next-chat prompt in `research/SESSION.md`. Append one entry to `research/SESSION-LOG.md` at closure.

Leave task execution for a new chat explicitly assigned by the user. Never implement, publish, create tracker issues or change Git state as a side effect of task planning. Each commit, push and merge needs separate explicit permission.

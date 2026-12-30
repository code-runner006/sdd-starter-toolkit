---
name: implement-task
description: Implement or resume exactly one approved feature task or corrective task from tasks.md. Use the separate tdd skill in the same chat for testable behaviour. Check prerequisites and protected behaviour, record evidence, request commit approval and hand off without starting the next task.
---

# Implement one approved task

Own the work for one task ID. The separate `tdd` skill guides the testing cycle. Keep responsibility here for scope, execution, task status, permissions and handoff.

## 1. Confirm the assignment before editing

1. Read `AGENTS.md` and `research/SESSION.md`. Identify the assigned feature, milestone and task ID from the user's request and `ROADMAP.md`. Read the approved `spec.md`, `plan.md` and `tasks.md` in `specs/<module>/<ID>-<feature>/`. For a corrective task, read its source. Use the finding in `verification.md` for a review defect or the originating task’s blocker evidence in `tasks.md` before review.
2. Check that the user assigned this task, the relevant revisions were approved and direct prerequisites are satisfied. Reuse documented approvals. If the assignment is ambiguous, recommend the first eligible task and ask one question. Leave unapproved work pending.
3. Verify the project and current changes. With Git, check the branch, commit, staged and untracked files. Use the feature branch until integration and a separate fix branch for an integrated feature. Without Git, identify the agreed snapshot. Preserve unrelated work. Resolve conflicting edits, an unexpected branch or another active writer before modifying affected files.
4. Identify the expected behaviour, acceptance criterion IDs, allowed files and sections, exclusions, required checks and the plan's **What Must Remain Unchanged** constraints. Inspect relevant code and tests. Compare actual state with the handoff before resuming. If a check or command may still be running, verify its state before repeating it.
5. Briefly state the task, expected result and how to check it. Use `handoff` to save the initial checkpoint. Respect read-only requests throughout, including for status files. When authorized, mark the assigned task **In progress** and the feature **In development** when implementation begins. Flag stale verification. Keep prior integration evidence.

## 2. Implement and test in the same chat

- Use the project's existing tools and conventions. Check the relevant starting behaviour when feasible and record pre-existing failures. Keep commands and data within the approved environment. Avoid live services, charges and destructive actions without authorization.
- For a testable behaviour change or bug fix, invoke `tdd` before changing production behaviour. If native skill loading is unavailable, read the project's `tdd` instructions directly. If the file is missing, flag it and use the approved test-first steps in the task where sufficient. Never claim to have loaded an unavailable skill.
- Give `tdd` the task ID, intended behaviour, approved examples, test interface, allowed changes and protected behaviour. Keep it in this chat. It receives no permission to start another task, launch an agent or commit.
- Work through one observable case at a time. Confirm that a test fails for the intended reason, implement the smallest correct change, then rerun the test. For an unexpected pass, check whether the behaviour already exists and whether the test exercises it. Never manufacture a failure. Record existing coverage honestly.
- Make only necessary in-scope improvements to the changed code while tests pass. Recheck after cleanup. Keep working until the assigned outcome and required checks are satisfied or a specific blocker prevents progress.
- For work with an approved manual check, follow the documented steps and record the observed result. If the planned testing method becomes impractical, propose a replacement and obtain approval before changing the test method. Preserve the required outcome.
- Save checkpoints after meaningful changes, test outcomes or blockers. Preserve the exact next check so a fresh chat can resume this same task after an interruption.

## 3. Handle discoveries without expanding scope

| Discovery | Response |
| --- | --- |
| A test fails as intended before implementation | Proceed with the approved TDD case. |
| A check fails unexpectedly or a correction fails | Pause edits. Use `systematic-debugging` with the user. Obtain approval for each specific correction before editing. Preserve valid assertions. |
| A required check fails outside scope or cannot run | Keep the task open. Record evidence, impact and the smallest step needed to resume. |
| A protected boundary or approved decision must change | Pause affected edits. Explain what fails, recommend the smallest safe revision and wait for approval. Follow the scope rules in `AGENTS.md`. Revise the affected approved source before updating dependent plans or tasks. |
| A separate defect blocks the task | Save the original ID and return point. Propose a separate corrective task. Return to the original task in its own chat after the required checks or re-verification pass. |
| An optional improvement appears | Follow `plan-roadmap` to record it once under Future improvements when authorized. Continue the current task. |

Use `research` for factual gaps within its approval limits. Obtain separate permission for any background agent. Do not rewrite an approved requirement or disable a test to make the task pass.

## 4. Verify and record the result

1. Run the task's acceptance checks, protected-behaviour checks and relevant regression tests. Run project-required checks, including the full suite where required. Inspect the final changes for unrelated edits, sensitive data, accidental dependency changes and scope drift.
2. Update only the assigned task's status in the **Execution order** table in `tasks.md`. Fill **Execution evidence** with changed files, actual commands or manual steps, expected and observed outcomes, checks skipped and why, and remaining issues. Preserve prior evidence and unrelated entries.
3. Mark the task complete only when all required checks pass and the agreed outcome is demonstrated. Track commit status separately. Reserve **Under verification** for the start of a fresh review-only chat after all implementation tasks are complete. Never mark a feature verified from a single task result.

## 5. Commit only with permission and hand off

- With Git, for a successful task propose one commit covering the task and its tests. Before asking, show the result, exact files, test evidence, unresolved risks and proposed commit message. Checkpoint the pending approval. Keep the work uncommitted until the user explicitly approves that commit.
- After approval, recheck the diff and staged content. Include only the approved changes. If the scope changed, show the difference and renew approval. Verify the resulting commit and remaining working changes. Never make a second automatic commit for the handoff. Each push and merge requires separate explicit approval.
- Follow `handoff` before the closing reply. Save the current state and copyable next-chat prompt in `research/SESSION.md`. Check the session ID and log the closed chat once in `research/SESSION-LOG.md`. If writes are unavailable, provide the recovery note first in chat and identify unsaved work.
- Point the next prompt to the pending approval, the same unfinished task, the next eligible task or independent verification, as appropriate. Include the required paths, restrictions and next action. Stop without executing the next assignment.

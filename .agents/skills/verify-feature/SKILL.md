---
name: verify-feature
description: Verify one completed feature against its approved requirements and review the code in a fresh review-only chat before merge. Scale the depth to complexity and risk. Record evidence, separate required corrections from optional improvements, and recheck a feature after approved fixes.
---

# Verify a feature and review its code

Use one review and one `verification.md` for the whole feature. Give separate answers to two questions. Does the feature deliver the approved behaviour? Does the implementation meet the project's standards and protect existing behaviour?

## 1. Establish what is being reviewed

1. Start in a fresh chat after all implementation tasks for the feature are complete. For re-verification, also check that the assigned corrective tasks are complete. If work is unfinished, identify the next unfinished task and stop the final review. Label any requested early feedback as preliminary.
2. Read `AGENTS.md`, `research/SESSION.md`, the relevant entry in `ROADMAP.md` and the approved `spec.md`, `plan.md` and `tasks.md` in `specs/<module>/<ID>-<feature>/`. Read the previous report if present. Consult only relevant standards, architecture decisions and interview records. Reuse approved decisions. Ask one focused question with a recommendation if a gap prevents a fair check.
3. Confirm the intended base, feature branch, reviewed commit and working changes, including staged, unstaged and untracked files. Identify which changes belong to the feature. Include any uncommitted work in the review record so the reviewed state can be reproduced. Without Git, identify the exact snapshot by other available evidence. Preserve unrelated work.
4. Checkpoint with `handoff`. When authorized, mark the feature **Under verification**. If the evidence or baseline is uncertain, record the gap. Never sign off on an unidentified version.

Keep the review independent. Leave code, tests, dependencies, approved requirements, plans and task definitions unchanged. Write only the report, handoff and authorized progress updates. For a read-only request, return everything in chat. Never launch another agent without separate permission.

## 2. Choose the depth

Base the decision on both complexity and the consequences of failure. Record the reason in one sentence. Increase depth if the review reveals a wider impact.

| Depth | When to use it | What to do |
| --- | --- | --- |
| Light | A simple, local, low-risk change such as sorting an existing list | Inspect the change and its tests. Check the user flow, relevant boundary and protected behaviour. Keep the report short. |
| Detailed | Complex interactions or significant risk, even in a one-line change | Trace affected callers and data across boundaries. Examine relevant failure paths, integration, access controls, data integrity and recovery. Record evidence for each material risk. |

Both depths cover every acceptance criterion, required check and item in **What Must Remain Unchanged**. A short review may combine related checks with clear results. Skip irrelevant extra sections. Avoid expanding into a general audit of the repository.

## 3. Check the feature as a user would

- Map the acceptance criteria in `spec.md` to the task coverage, the plan's **Test strategy** and **Independent feature verification** in `tasks.md`. Include applicable project checks and required regression tests.
- Independently exercise the main journey across the completed tasks through the approved interface. Check the expected outcome and protected behaviour. Include agreed error cases. A passing set of isolated task tests alone cannot demonstrate the integrated result.
- Reuse other evidence only after checking that its version, environment, inputs and coverage still apply. Label reused evidence and cite its source. Rerun affected checks after relevant changes. Follow any requirement for fresh runs or a full suite.
- Use permitted tests, isolated data and approved manual steps. Avoid destructive operations, live data and paid services without authorization. If you cannot run a required check safely, describe exactly what is missing and how to complete it.
- Record each expected and observed result with a reproducible command, manual step or evidence reference. Use **Passed**, **Failed**, **Blocked** or **Not run**. Keep pre-existing failures visible and distinguish them from confirmed regressions. Mark setup failures that prevent observation as **Blocked**. Mark a demonstrated mismatch as **Failed**.

## 4. Review the code in the same chat

Inspect the full feature change against its base, including relevant callers, tests and configuration. Check that changes stay within scope, follow documented rules, respect interfaces and preserve the plan's protected boundaries. Look for concrete defects, unnecessary complexity that creates a real risk, and tests that could pass despite incorrect behaviour.

Follow the risks raised by the change. For example, when access rules change, check both who can and who cannot see the data. Reference the affected file and symbol or line, the applicable rule and the impact. Treat personal style preferences as optional. Clearly label any uncertainty.

## 5. Classify findings and decide

Give each distinct problem one stable ID such as `F-01`. Reuse it across checks and later reviews. Include the feature ID in references outside this report, for example `AU-001/F-01`. Ask what agreed result would fail if the change waited.

- **Critical blocker** — A serious risk such as exposing private records or losing data. Stop unsafe checks, warn the user promptly and preserve the evidence without exposing sensitive values.
- **Required correction** — A demonstrated violation of an agreed outcome, protected behaviour or required standard. Specify the smallest corrective task and a check that would prove the issue is fixed.
- **Optional improvement** — The agreed outcome still holds. Record a useful idea once under **Future improvements** in `ROADMAP.md` when authorized, or suggest it briefly. Keep it outside the completion decision.

Give each review area its own verdict. Apply the following rules in order, then use the same priority for the overall result.

| Verdict | Rule |
| --- | --- |
| Needs correction | A required check has failed or a critical blocker or required correction is confirmed. Also list outstanding checks. |
| Incomplete | No confirmed failure takes priority, but required evidence is missing, stale, blocked or untested, or a material concern remains unresolved. |
| Verified | All required checks for the area passed with current evidence and no required finding is open. Overall verification requires both areas to be verified. |

## 6. Record the result and stop

Use `templates/verification-template.md` for the feature's `verification.md`. Confirm the reviewed state still matches the evidence before closing. Preserve previous results. In a fresh review after corrections, link finding IDs to corrective task IDs, repeat failed and affected checks, confirm the integrated journey and carry forward only valid evidence. Reopen a finding if the problem returns.

When authorized, mark the roadmap **Verified** only for an overall Verified result. Otherwise keep the issue visible with its next action. Use **Blocked** if progress cannot continue and record the condition for resuming. Reserve **Merged** for confirmed integration.

For confirmed defects, recommend corrective tasks. Leave `create-tasks` and approval of the revised breakdown to a separate assignment. Leave fixes to `implement-task` and `tdd`. Request a fresh verification chat after those tasks are complete. For incomplete evidence, identify the next missing check. Stop once the approved questions are answered. Never automatically commit, push or merge. Each requires separate explicit approval.

Follow `handoff` before the closing reply. Save the result, reviewed version, outstanding IDs and copyable next-chat prompt in `research/SESSION.md`. Keep one entry per closed chat in `research/SESSION-LOG.md`. If writes are unavailable, give the recovery note first and identify unsaved records.

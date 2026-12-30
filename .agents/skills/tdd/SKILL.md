---
name: tdd
description: Apply test-driven development to an approved behaviour change, bug fix or corrective task. Use in the current implementation chat before changing production behaviour. Reuse the testing strategy approved during the feature technical interview. Work one observable case at a time, protect existing behaviour and return evidence to the calling task.
---

# Test-driven development

Help the assigned task prove one behaviour at a time. Run this skill in the same chat as `implement-task`. It can also guide a separately assigned bug fix. Keep the current task ID, scope and permissions. Leave commits, progress updates and the final handoff to the calling workflow.

## 1. Reuse approved decisions

For a feature task, read the current task in `tasks.md`, its acceptance criteria in `spec.md`, and **Test strategy** and **What Must Remain Unchanged** in `plan.md`. Reuse the context already loaded by the caller. Consult `research/notes/<ID>-technical-interview.md` if a decision needs clarification. For a corrective task, check the linked review finding in `verification.md` or the original blocker evidence in `tasks.md` if review has not yet occurred.

- Identify the observable result, test interface, representative inputs, expected output, protected behaviour and permitted environment. Use the approved checks without asking for repeated confirmation. For a standalone assignment, rely on the behaviour and test scope the user explicitly authorized.
- Choose routine test names and fixtures using the project's conventions. If a new decision would affect requirements, coverage, permissions, cost or protected behaviour, pause the affected work. Explain the gap and ask one focused question with a recommendation. Update affected records through their approval process.
- Use approved local test data and isolated environments. Avoid real user data, live transactions, secrets and paid services. Respect tool permissions. Stay in the current chat and do not launch another agent.
- Check relevant existing tests and starting failures when possible. On resumption, inspect the saved state and current files. Continue from the last confirmed step. Never undo working code just to repeat an earlier failure.

## 2. Repeat one small cycle

### Red — show the missing behaviour

1. Pick one case from the current task. Define the starting conditions, action and expected result using the approved requirement or an independently worked example.
2. Write or reuse a focused test through the agreed interface. Check what a caller can observe. Use realistic substitute data for external dependencies when approved. Avoid duplicating the implementation's logic to calculate the expected value.
3. Run the focused test before changing production behaviour. Record the command, expected failure and actual result. Confirm that the failure demonstrates the missing behaviour or reproduces the defect.

If setup, imports, a broken fixture or an unrelated failure prevents the check from reaching its assertion, pause and use `systematic-debugging` with the user before attempting a correction. Mark the case blocked if it cannot be resolved within scope. For an unexpected pass, check that the test actually ran and can detect the relevant mistake. If the behaviour already works, record the evidence, keep any useful authorized regression test and skip unnecessary production edits. Never manufacture a failure.

### Green — satisfy the case

Make the smallest correct change that satisfies the approved behaviour and preserves the protected rules. Run the same test again. For unexpected failures, pause edits and use `systematic-debugging`. Obtain approval for each correction. An expected initial failure does not count as a failed fix. Never hard-code the example, weaken a valid assertion, skip a failing test or change the requirement to obtain a pass. Verify nearby behaviour that could have been affected.

### Refactor — clean up only when useful

After the relevant tests pass, make only necessary local improvements within the approved boundary. Keep observable behaviour unchanged. Repeat the focused and affected checks after cleanup. If a broader improvement is optional, leave it for the roadmap. Stop cleanup when the agreed checks pass and the task's code is clear.

Repeat the cycle for the remaining approved cases in this task. Keep testing and implementation together. Never start another task.

## 3. Handle exceptions honestly

- **Approved manual check.** Use the agreed setup, steps and expected result. Record what happened and the limits of the check. Label the evidence as manual.
- **Automation becomes impractical.** Explain the obstacle and propose an equivalent check. Obtain approval before replacing the agreed method. Leave a required check open until performed.
- **Bug fix.** Reproduce the defect with a focused regression test where feasible. Keep that test after the correction. If reproduction fails, explain what was attempted and avoid speculative edits.
- **Scope conflict.** If a protected rule would need to change or a separate defect blocks progress, return the blocker to the caller with the current task ID, evidence and smallest proposed next step.

## 4. Return evidence and stop

Run the approved checks for protected behaviour and relevant regressions. Coordinate broader checks with `implement-task` to avoid repeating identical runs on unchanged code. After any relevant change, rerun affected checks. Report actual results separately from expected results.

For each criterion, return the test or manual check, initial result, final result, relevant changes, remaining risks and any failed, skipped or blocked checks. Include the exact next check if interrupted. Pass meaningful checkpoint information to the caller for `handoff`. For standalone use, follow the project's handoff rules directly.

Leave a task open if a required check failed or remains unperformed. Task-level success leaves independent feature verification for its own fresh chat. Never approve your own work, commit, push or merge through this skill.

## Example cycle

Assume `CT-001-T03` requires the complaint owner to see updates in newest-first order. The existing rule restricts access to the owner.

- **Red.** Supply same-day updates in the order 10:05, 09:10, 11:00. Expect 11:00, 10:05, 09:10 at the agreed interface. Confirm that returning the original order fails the check.
- **Green.** Correct the ordering within the approved component and rerun the same case.
- **Refactor.** If useful, simplify the ordering code and rerun the checks. Verify that a different citizen still cannot view the timeline.
- **Stop.** Return the observed evidence. Leave unrelated presentation improvements for later.

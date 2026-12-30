---
name: systematic-debugging
description: Investigate unexpected failures with the user. Use when the cause is unclear, a working feature breaks, a correction fails, a bug crosses modules or the user asks for debugging. Explain the evidence, get approval for each correction and reassess after two failed fixes. Keep verification review-only.
---

# Debug with the user

Help the user understand what failed, why it happened and how to prove that it is fixed. Keep the investigation in the current chat and respect the assignment that brought you here.

## 1. Recognize when to start

- During `implement-task` or `tdd`, use this process for unexpected failures. A test failing for the intended reason before implementation is a normal TDD step. Once an unexpected failure occurs, explain the evidence and obtain approval for the proposed correction even if the cause looks simple.
- During `verify-feature`, investigate and explain within the review permissions. Record confirmed defects and the proposed regression check in `verification.md`. Leave implementation and test edits for a separately approved corrective task in a new chat.
- For a direct debugging request, establish whether the assignment covers investigation only or also permits a correction. Preserve any read-only restriction. A diagnosis alone grants no permission to change files.

Check `AGENTS.md`, the current handoff, the relevant task or finding, acceptance criteria and the plan's **What Must Remain Unchanged**. Reuse context already checked. Confirm the current version, local changes and earlier attempts. On resumption, recover the failure count and any pending decision before proceeding.

## 2. Share the problem and investigation plan

Explain the expected behaviour, what actually happened, who is affected and what you will check first. Invite the user's observations, especially recent changes or steps that reliably trigger the problem. If a missing detail affects the investigation, ask one focused question and explain why it matters.

Proceed with safe, authorized inspection and diagnostic checks without waiting for routine confirmations. Respect the approved environment. Ask before actions outside those permissions, including adding instrumentation to files, using live data or incurring charges. Use the project's research rules for external questions.

## 3. Trace the first point of failure

1. Reproduce the smallest failing case with safe data. Record the input, expected result, actual result and relevant environment. If the problem is intermittent, capture when it occurs and compare successful runs. If reproduction is unavailable, label the uncertainty and request the smallest useful observation.
2. Compare a working example with the failing one. Trace the affected value or action across relevant boundaries until you find where it first differs from the expected result. Check whether setup, test data or an incorrect expectation explains the failure.
3. State one possible cause, the evidence behind it and what observation would disprove it. Use the smallest permitted check to distinguish it from alternatives. Adjust the explanation when the evidence changes. Avoid speculative edits.
4. Share meaningful discoveries as they happen. Explain what you ruled out, what you learned and what you will check next. Give the user room to redirect the investigation. Skip narration of routine commands.

If checks stop producing new evidence, pause and explain the information or decision needed. Never keep repeating the same diagnostic just because no fix has been attempted.

## 4. Agree on the correction

Explain the cause in plain language. Show how it produced the symptom, the evidence supporting it, affected behaviour and any remaining uncertainty. Label a suspected cause clearly. If evidence is insufficient, propose a targeted diagnostic step before offering a correction.

For a confirmed defect, present the smallest sound correction, meaningful alternatives and trade-offs, affected components, protected behaviour and the check that will prove success. Recommend one approach. In a review or diagnosis-only assignment, report the finding and stop before editing.

For an in-scope implementation, invite questions and obtain explicit approval for that specific correction before editing. An earlier approval counts only if it covers this exact attempt and the evidence and scope still match.

If the desired behaviour was never agreed, or the correction changes another feature, use **Change management and scope control** in `AGENTS.md`. Preserve the original task ID and return point. An approved idea still needs the appropriate task and permission to implement it.

## 5. Apply and verify one approved correction

Within an authorized implementation assignment, use `tdd` to reproduce the defect with a focused regression test that would catch it again. Reuse an existing failing test when suitable. Follow approved manual steps where applicable. Confirm that the check fails for the relevant reason, make the agreed change and repeat the same check.

Check affected behaviour and the plan's protected items. Keep valid assertions intact. Report observed results and any remaining risk. If a required check cannot run, leave the correction unverified and identify how to complete it. Leave feature-level verification to its own fresh chat.

## 6. Involve the user after every failed correction

A failed correction is a distinct attempted fix that evidence shows did not resolve this defect or caused a related regression. Count attempts for the same defect across chats and tools. If the previous outcome is uncertain, check the current state with the user before trying again. Repeated test runs, rejected hypotheses, blocked runs and expected TDD failures do not add attempts.

| Outcome | Required response |
| --- | --- |
| First correction fails | Pause edits. Explain the change, what failed, what that rules out and what remains uncertain. Gather safe evidence as needed. Discuss the revised approach and get fresh approval before attempting another correction. |
| Second correction fails | Stop the cycle. Summarize both attempts and evidence. Reassess the requirement, design, module boundaries and environment with the user. Recommend a new direction and wait for their decision. A further correction needs explicit approval of the revised approach. |
| A later approved correction fails | Reassess again with the user. Keep the history and require a new decision before any further correction. |

Never stack speculative fixes or discard someone else's edits. Explain any partial changes still present and agree on how to handle them before continuing.

## 7. Close the investigation

Explain the cause, what changed, why it worked, the checks performed and what remains open. When useful, give one practical lesson for avoiding a similar bug.

Use the existing task evidence or verification report. Pass the cause, attempt count, observations, pending approval and exact next step to the calling workflow for `handoff`. For standalone work, follow `handoff` directly. Where permitted, checkpoint each failed attempt and save progress before waiting for important decisions. For read-only work, provide the recovery note in chat. Avoid a separate debugging document or duplicate session log. Leave commits, pushes and merges to the project's approval process.

## Example

A citizen's new complaint is missing from their history. The stored record and server response both contain it. Tell the user that the next check is how the screen filters those records. If a controlled comparison shows the filter excludes the approved initial status, explain the mismatch. Ask for approval to correct the filter and test that the owner sees the complaint while another citizen still cannot. In a verification chat, record the finding and stop before editing.

---
name: handoff
description: Preserve and resume one project assignment across chats or coding tools. Use at session start, after meaningful progress, before a pause or tool switch, during recovery, and before the closing reply. Save the current state and a ready-to-paste prompt in research/SESSION.md, then log each closed session once in research/SESSION-LOG.md.
---

# Project handoff

Give the next agent enough information to continue one assignment without the previous chat. Save progress while working. A sudden cutoff can happen before any warning.

## Keep two records

- **Current state** — Replace `research/SESSION.md` with a short, self-contained snapshot. Keep the latest state, open decisions and exact next action. Preserve important unsaved context from the previous snapshot until it has a reliable home.
- **History** — Append one concise row per closed or interrupted session to `research/SESSION-LOG.md`. Never append a row for each checkpoint. Use the session ID to prevent duplicates. If a log already contains duplicate rows, flag the issue instead of rewriting history.
- Use `templates/session-template.md` when present. All paths are relative to the project root. Use the fields below if the template is missing. Link existing documents by path and ID. Omit transcripts, raw logs, credentials, tokens, private links and unnecessary personal information.

## 1. Start or resume

1. Read `AGENTS.md`, then the existing `research/SESSION.md` before replacing anything. Read only the referenced documents needed for the assignment. Use the log for recovery or missing context. Respect the user's latest instructions and any read-only limits.
2. Verify the project and inspect the relevant files. With Git, compare the branch and commit with the checkpoint. Review intervening commits, staged and unstaged edits, deletions and new untracked files. Without Git, compare saved files with the task, earlier notes and available evidence. Preserve other people's work. Never assume another device has received local edits. Before switching branches or tools, preserve the checkpoint and pending changes. Compare session IDs and branch history after switching. Reconcile divergent checkpoints before replacing either.
3. After a cutoff or tool switch, check for work the checkpoint missed **before editing or retrying anything**. Compare actual contents, even in files already listed, with the last confirmed result and the assigned task. Look for partial changes and recorded work that is missing. Check running processes, other active agents and evidence of side effects before repeating any operation. Treat uncertain results as unverified.
   - Briefly report any differences. Preserve unexplained edits and avoid guessing who made them. If a discrepancy affects the assignment, pause that part and resolve it with the user. Ask one focused question when needed.
   - Carry the findings into the next checkpoint. Once the state is clear, resume at the first unfinished step within existing approvals. If the edit is present but its check is missing, verify it before considering another edit.
4. Skip log repair for an empty starter, but still inspect any existing work. Never invent a previous ID. If prior work has no reliable ID, preserve its evidence and flag the gap. When taking over after an abrupt cutoff with a known ID, check whether the old ID already has a log row. If a verified snapshot marked `Closing` survived, use its recorded outcome to repair a missing row. Otherwise record the previous session as interrupted, using only confirmed evidence. Preserve the previous snapshot until recovery is secure.
5. Assign a unique session ID using the project's convention. Keep that ID for the same chat and reference the prior ID on a new chat. Use safe replacement and read back each saved snapshot. If writes are restricted or fail, give the recovery note in chat. Before starting work, save the objective, starting state, restrictions and immediate next step as the first checkpoint. Carry forward unfinished work and pending approvals.

## 2. Checkpoint meaningful progress

Refresh the current state after an approved decision, important edit, test result, blocker or change of direction. Save a checkpoint before a long operation and before waiting for an important approval. Skip routine conversation with no change in state.

- **Interview or planning** — Capture the last settled choice, relevant decision IDs, unresolved issue, next question and recommendation. Separate a proposed answer from an approved one. Track approval of the interview summary, record and associated document separately.
- **Implementation** — Keep the exact task ID, changed files, last verified result and next unfinished action. Distinguish a failing test, an untested change and a verified fix. Update the assigned task record when appropriate. Keep one implementation task per chat.
- **Verification** — Keep the acceptance criteria checked, evidence, failures and remaining checks. Preserve the review-only boundary. Leave fixes for separately approved corrective tasks.

Label each in-progress snapshot `Checkpoint`. Every snapshot must include a short **Resume here** section and a ready-to-copy next-chat prompt. Record the assignment and status, last confirmed result, unfinished work, pending permissions, next action and key paths. When time or quota is short, save these essentials immediately with the session ID. Expand only if time allows.

## 3. Save before the closing reply

1. Finish the authorized record updates for this assignment. Check the actual files and test evidence again. Mark each item accurately as completed, in progress, awaiting approval, blocked or interrupted. Leave uncertain results explicitly unverified.
2. Mark the snapshot as `Closing` and save the final `research/SESSION.md`, **including the exact next-chat prompt**. Verify the saved ID, status, next action and prompt by reading them back. Use a safe replacement for every save so that a failed write preserves the last good snapshot.
3. Check the log for this ID. If absent, append one row with session ID, date, assignment, outcome and next step. Verify that the row is present exactly once. Keep earlier rows intact. If a later approval changes the final state within the same chat, refresh the snapshot and preserve a single log row for that ID.
4. Only then send the closing reply. Briefly report the result, changed files, checks and anything pending. Provide the same prompt in a copyable block and say when to switch chats. If approval is pending, make that the next action. Never begin the next assignment automatically.

If the user forbids edits or storage is unavailable, respect that boundary. Put the recovery note and prompt first in chat, identify exactly what was saved or remains unsaved, and never claim a successful write. If only the log failed, keep the verified snapshot and flag the missing row for recovery.

## Snapshot checklist

| Field | What to record |
| --- | --- |
| Identity | Session ID, previous ID when relevant, date and time with time zone, stage, module, feature and task IDs where applicable |
| Assignment | Snapshot type (Checkpoint or Closing), one objective, current status, scope limits and approval state |
| Workspace | Project, branch, last verified commit, uncommitted work, relevant changed paths and ownership if known |
| Progress | Completed work, unfinished edits, approved decisions and pending questions |
| Evidence | Actual checks or commands, outcomes, failures, skipped checks and running or unknown operations |
| Continuation | Blockers, one next action, required documents, suggested skill if helpful, restrictions and copyable prompt |

## Next-chat prompt

Write a concrete prompt using the current files and IDs. Tell the next agent to check for unrecorded changes and running work before resuming. Remove placeholders. Keep any unapproved future work conditional. For a completed task, identify the next assignment the user can choose to start. For unfinished work, resume only the same assignment.

Example for an interrupted interview:

> Read AGENTS.md and research/SESSION.md. Check the project for unrecorded edits and running work first. Resume the AU-001 requirements interview using project-interview. Read the AU-001 entry in ROADMAP.md and the relevant module requirements listed in the handoff. The sign-in method is settled. Ask the pending question about expired links with your recommendation, then wait. Do not draft the spec before approval or write code.

## Permission boundaries

A handoff records authorization. It cannot grant new permissions. Keep approved documents unchanged unless the user approves a revision. Never stage unrelated files, discard work or automatically commit, push or merge. Before proposing a commit, show the work, changed paths, checks and proposed message. Obtain separate explicit approval for each commit, push and merge, including documentation changes. If the user requests a read-only inspection, apply that limit to handoff files too.

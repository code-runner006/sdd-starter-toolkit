<!-- Use the two blocks separately. Replace the current snapshot in research/SESSION.md and keep the history in research/SESSION-LOG.md. Fill in the prompts and remove unused fields. Omit transcripts, raw logs, sensitive details and secrets. -->
<!-- Read the previous snapshot and reconcile it with the workspace before replacing it. Preserve unsettled decisions and unsaved work. For read-only work or a failed save, give the recovery note and prompt first in chat and identify anything unsaved. -->

# Current session

**Session** [Unique ID for this chat] · **Previous** [Prior ID or None]  
**Updated** [Date, time and time zone] · **Snapshot** [Checkpoint or Closing]  
**Project and stage** [Project, stage and applicable module, feature and task IDs]

## Resume here

<!-- Required in every snapshot, including a minimal checkpoint. Keep each item short. After a cutoff, compare the actual work with the last checkpoint before filling this in. Include any unrecorded changes and unresolved gaps in the result and open items below. -->

- **Assignment** — [One objective and its status.]
- **Last confirmed result** — [What is present now, where and what confirms it? Distinguish a saved edit from a verified outcome.]
- **Still open** — [First unfinished step, blocker or unverified result. Flag commands that may still be running.]
- **Permissions** — [Approved scope, restrictions and any decision still needed. Identify the exact revision or correction when relevant.]
- **Next action** — [One concrete step. If approval is pending, give the question to ask before proceeding.]
- **Read first** — [Only the essential project-relative paths, sections and IDs.]

## Next-chat prompt

<!-- Write the actual prompt. Use the same text in the closing reply. For a completed assignment, offer the next assignment as a choice and wait for the user to start it. -->

```text
Read AGENTS.md and research/SESSION.md. Compare the checkpoint with the actual files, including edits it may have missed. Check running work and results before repeating any step.
Preserve unexplained changes. If a discrepancy affects the task, resolve it with me first. If the assignment is unfinished, resume its first unfinished step within existing approvals. If complete, wait for the next assignment.
[Identify the assignment and relevant records. State where work stopped, what is allowed and the exact next action or pending question.]
```

<!-- Save the restart information above first when time or quota is short. Keep the last good snapshot safe until its replacement succeeds. At closing, verify the saved session ID, status, next action and prompt before updating history or sending the final reply. -->

## Workspace and evidence

- **Workspace** — [Branch and last verified commit if Git is available. Identify changed and untracked paths, unfinished edits and ownership where known.]
- **Checks** — [Actual checks or commands and results. Distinguish passed, failed, skipped, running and unknown. Link detailed evidence.]
- **Decisions** — [Approved decision IDs, open questions and any recommendation awaiting confirmation.]

<!-- Keep only relevant details below. Reference existing records and avoid repeating the summary. -->

- **After an interruption** — [Where does actual work differ from the checkpoint? Identify any partial or missing edits, unknown ownership or unconfirmed operations. Link evidence and state what still needs checking. Omit when there is no discrepancy.]
- **Interview** — [Last settled choice and next question. Track approval of the summary, interview record and resulting document separately.]
- **Debugging** — [Defect, known or suspected cause, failed correction count across chats and tools, evidence and pending approval. After two failed fixes, pause for reassessment with the user.]
- **Verification** — [Criteria checked, findings and remaining checks. Keep this chat review-only.]
- **Return point** — [If work was interrupted by a dependency, name the original task, the condition for resuming and the first check to finish.]

---

<!-- Copy the following block to research/SESSION-LOG.md when starting the log. Append only the row for each closed or interrupted session. Never log individual checkpoints. -->

# Session history

| Session ID | Date | Assignment | Outcome | Next step |
| --- | --- | --- | --- | --- |
| [ID] | [Date] | [Stage and relevant IDs] | [Confirmed outcome or interruption] | [Action or pending decision] |

<!-- Check the ID before appending and verify exactly one row afterwards. Preserve earlier sessions. If the same chat receives a late approval, update its existing row. Flag any duplicates. On recovery, use a verified Closing snapshot to restore a missing row. Otherwise mark the interrupted chat once using only confirmed evidence. -->

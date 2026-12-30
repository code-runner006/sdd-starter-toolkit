# Spec-Driven Development Starter Toolkit

Decide what a user needs to do and how you’ll check it. Then build one small, testable part at a time.

**Returning?** Copy the next-chat prompt from `research/SESSION.md`. If work stopped unexpectedly, use the [recovery prompt](#pause-switch-tools-or-recover).

## Set up once

Extract the ZIP separately. Find the folder containing [AGENTS.md](../../AGENTS.md).

- **New project** — Copy that folder’s contents into your empty project folder. Include `.agents/`, which may be hidden.
- **Existing project** — Copy missing files only. Compare overlapping instructions before combining them. Preserve your code and records.

Open the main project folder in your coding tool. All paths below start there.

| Location | Purpose |
| --- | --- |
| `README.md` | Your project’s own guide. The toolkit leaves this path free. |
| `docs/sdd-toolkit/README.md` | This toolkit guide. |
| `AGENTS.md` and [CLAUDE.md](../../CLAUDE.md) | Shared rules and the one-line import for Claude Code. Keep them together. |
| `.agents/skills/` and `templates/` | Job instructions and formats for the results. |
| `research/` | Session handoffs, decisions, sources and interview notes. |

## Choose your first prompt

### Starting with an idea

Replace the brackets with a sentence about your idea.

```text
Read AGENTS.md and research/SESSION.md. Start project discovery only.
My idea is [describe your idea].
Ask one question at a time. Help me identify the smallest useful outcome.
Confirm the summary with me before drafting the discovery record.
Ask me to approve the record, then prepare the handoff. Leave coding for later.
```

For a deadline tracker, a first outcome could be “I can add an assignment and see when it’s due.” Calendar sync can wait.

### Starting with existing code

```text
Read AGENTS.md and research/SESSION.md. Inspect the code, tests and
documentation. Tell me what exists, what you can verify from the files
and where to resume. Keep this read-only. Give me the handoff in chat
and wait for my decision.
```

## How the work progresses

Give each chat **one assignment** in plain English. The assistant selects a skill and prepares each document when needed.

| Stage | What you review |
| --- | --- |
| Define the project | Approve `research/notes/project-discovery.md`. Use a new chat for the project requirements in `PRD.md`. |
| Map modules and features | Review shared requirements and one document per module in `prd/`. Give each feature one owner. |
| Design and plan | Review the technical interview and `ARCHITECTURE.md`. Use a separate chat for `ROADMAP.md`. |
| Prepare a feature | Use three chats. First, the requirements interview and `spec.md`. Second, the technical interview and `plan.md`, including tests and what must stay unchanged. Third, `tasks.md`. |
| Build and verify | Assign one approved task per chat. Review changes and test results. When all tasks are complete, use a fresh review-only chat for `verification.md`. |
| Finish a milestone | Check the complete user journey across modules. Save optional ideas under **Future improvements** in `ROADMAP.md`. |

Find a feature’s records in `specs/<module>/<ID>-<feature>/`. Look up earlier choices in `research/DECISIONS.md` and their sources in `research/RESOURCES.md`.

**You decide when to proceed.** Approve each interview record before its related document. Approve the specification, plan and tasks separately before coding. Detailed research, new dependencies, scope changes and each debugging correction need your approval. Approve Git commits, pushes and merges separately.

## Pause, switch tools or recover

Ask the assistant to save and verify the handoff before switching. Open the same folder and branch in the next tool. Check that local edits came with you. Let only one assistant edit at a time. For earlier history, see `research/SESSION-LOG.md`.

After an unexpected interruption, paste this in a fresh chat.

```text
Read AGENTS.md and research/SESSION.md. Compare the last checkpoint
with the actual files, local changes and running work. Look for
unrecorded edits. Tell me what is verified, what is unfinished and
what still needs approval. Preserve unexplained changes and resolve
conflicts with me before continuing. Resume the approved assignment
at its first unfinished step.
```

If a skill fails to load, ask the assistant to read its file directly, such as `.agents/skills/project-interview/SKILL.md`. If saving fails, copy the recovery note and prompt from the chat.

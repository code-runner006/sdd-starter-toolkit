# Spec-Driven Development Starter Toolkit

A Markdown toolkit for building software with an AI coding assistant. Agree on what a user should be able to do, build one small part at a time, and keep enough evidence to pick up where you left off.

**[Start with the guide](docs/sdd-toolkit/README.md)** · [Explore the 12 skills](.agents/skills/) · [Browse the 11 templates](templates/)

## What does a milestone look like?

Imagine building an assignment tracker. The first milestone is complete when a student can add an assignment, reopen the app and see the correct due date.

If the date changes after reopening, fix it before closing the milestone. If a calendar view sounds useful, record it under **Future improvements**. The student can already achieve the agreed outcome without it.

That distinction keeps a project moving when there is always one more thing to improve.

## Get started

1. Download and extract the toolkit into a separate folder.
2. Copy `.agents/`, `templates/`, `research/`, `docs/sdd-toolkit/`, `AGENTS.md` and `CLAUDE.md` into your project, keeping the same paths. Leave this repository's root README behind. For an existing project, copy only missing files and compare any overlapping instructions before combining them.
3. Open your project folder in a coding assistant that can read local files. Pick a starting point.

**New idea**

```text
Read AGENTS.md and research/SESSION.md. Start discovery for [your idea].
Ask one question at a time. Help me define the smallest useful outcome
and how we’ll know it works. Confirm the summary with me before
drafting the discovery record.
```

**Unfinished project**

```text
Read AGENTS.md and research/SESSION.md. Inspect the existing code, tests
and documentation without changing anything. Identify the original goal,
what the files show, what remains unverified and what is worth keeping. Compare resuming,
refactoring and rebuilding. Recommend one path and wait for my decision.
```

## How the workflow fits together

| Stage | What you decide or check |
| --- | --- |
| Discovery | Who needs the project and what is the smallest useful outcome? |
| Requirements and design | Which module owns each feature? How will the modules work together? |
| Roadmap | Which features are needed for the next demonstrable milestone? |
| Feature planning | What should happen, what must remain unchanged and how will we test it? |
| Implementation | Complete one approved task per chat and record the checks that actually ran. |
| Verification | Review the completed feature in a fresh chat, then check the full journey across modules. |

## Returning after a break

The [current session](research/SESSION.md) holds the next action and a prompt for a new chat. If a session ends unexpectedly, compare that record with actual edits and running work before retrying anything. The [session history](research/SESSION-LOG.md) keeps earlier outcomes.

The [project instructions](AGENTS.md) explain when to ask for approval. If your assistant does not discover a skill automatically, point it to the relevant file, such as [project-interview](.agents/skills/project-interview/SKILL.md). These instructions guide the assistant. Review its proposed changes and keep your tool’s permission settings in place.

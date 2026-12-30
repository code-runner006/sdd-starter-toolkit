---
name: plan-feature
description: Draft, review or revise plan.md for one approved feature. Use with the feature technical interview to translate a specification into a technical approach, affected files, protected behaviour, implementation sequence and checks. Require a What Must Remain Unchanged section. Stop before task breakdown or coding.
---

# Plan one feature

Produce a reviewable plan for the assigned feature. Use `templates/plan-template.md` to prepare `specs/<module>/<ID>-<feature>/plan.md`. Treat paths as relative to the project root. Keep planning, task approval and implementation separate.

## 1. Establish the assignment

- Read `AGENTS.md` and `research/SESSION.md` first. Check the feature ID, milestone, dependencies and status in `ROADMAP.md`. Use the approved `spec.md`, relevant sections of `PRD.md`, the module PRD in `prd/`, `ARCHITECTURE.md` and applicable decisions in `research/DECISIONS.md`.
- Verify the specification revision and approval. If missing or inconsistent, explain what is blocked and use `write-requirements` to resolve requirement changes with the user. Keep unapproved ideas outside the plan.
- On an existing project, check the branch and local changes. Inspect relevant code, interfaces, callers, data and tests. Identify what can be reused. Cite actual paths and names. Label proposed files as new. If code is absent or inaccessible, state the limitation and distinguish assumptions from observations.
- For a revision, compare the approved plan with the current evidence. Preserve approved content while the user reviews proposed changes. Avoid unrelated cleanup.

## 2. Complete the technical interview

Use `project-interview` in feature technical mode. Reuse decisions that still apply. For each unresolved choice, ask one question, explain realistic alternatives and give a recommendation with a reason. Wait for the user's answer. If existing decisions resolve the technical approach, summarize them for confirmation without repeating the interview.

Follow `research` for factual gaps. Obtain approval for detailed research unless already requested and separate approval for any background agent. Respect the project's cost limits.

Finalize the testing strategy in the feature technical interview. For each acceptance criterion and protected behaviour, agree where to observe the result, which inputs to use, what should happen and how to test it. Cover relevant error cases, integration checks, approved manual exceptions and environment limits. Reuse settled choices. Include the strategy in the interview record.

Confirm the technical decisions and obtain approval of `research/notes/<ID>-technical-interview.md` before drafting. Keep the interview and plan review in the same chat when possible. If a material decision arises while writing, pause that part, resolve it with the user and update the record with approval. Track these approvals separately from plan approval.

Copy the agreed testing decisions into the Test strategy section of `plan.md` with the interview reference. When reviewing the plan, check for omissions or contradictions. Approval of the plan and `tasks.md` lets `implement-task` and `tdd` reuse the agreed checks within an assigned task. No additional testing interview is needed. Existing tool permissions still apply.

## 3. Define the allowed changes

- Link the proposed approach to the approved feature goal and acceptance criteria. Identify the smallest sufficient change and its trade-offs.
- For each planned change, give a project-relative path or clearly bounded area, the action, affected functions or classes where known, and the reason. Include tests, dependencies, interfaces, data changes and compatibility implications where relevant.
- Describe the order of work and checks at a high level. Leave individual task IDs and execution checklists for `tasks.md`. Do not write production code or tests during planning.

## What Must Remain Unchanged

Require the exact heading `## What Must Remain Unchanged` in every feature plan, even when updating an older plan or working without the template. Fail the plan review if the section is missing, empty, generic, still contains placeholders or contradicts the proposed changes.

1. State that changes outside the approved scope require permission. Identify relevant nearby behaviour, permissions, interfaces, stored data or modules at risk. Focus on what a change might realistically disturb.
2. For each protected item, state what must stay true, why it matters and how to check it. A file may contain both editable and protected code. Limit edits to the approved part.
3. For a new project with no existing behaviour, protect the agreed boundaries and exclusions. Name the checks that demonstrate the feature stays within them. Never leave the section as “None” or “N/A”.
4. If the feature appears to require crossing a boundary, identify the affected acceptance criterion, show evidence, propose the smallest safe adjustment and explain its impact. Request explicit approval before revising the boundary or proceeding with affected work. Leave optional improvements under Future improvements in `ROADMAP.md` when authorized.
5. Carry each relevant restriction into the later task breakdown and verification. A new idea alone cannot reopen a completed module.

Example for a complaint timeline, assuming an existing access rule:

| Protected behaviour | Why it matters | How to verify |
| --- | --- | --- |
| Only the complaint owner can view the citizen timeline. | A new timeline view could expose another person's complaint. | Open the same timeline as its owner and as a different citizen. Only the owner should see the events. |

## 4. Review the plan

- Replace template prompts with project-specific content. For other sections that do not apply, give a brief reason.
- Map every acceptance criterion ID to a planned change or existing behaviour, a check and its expected result. Cover relevant errors, permissions, boundary cases and interactions with other modules. Include checks for the protected items even if no new acceptance criterion mentions them.
- Identify security, privacy, data migration and recovery concerns in proportion to the change. Explain any consequential risk or unresolved dependency. Use `design-architecture` to assess significant changes across modules before seeking approval.
- Check every proposed change against its justification. Remove unsupported additions from the draft. Resolve contradictions and blocking questions before requesting approval. Distinguish proposed checks from tests actually run.

## 5. Obtain approval and hand off

Show the user the exact plan revision, intended changes, protected behaviour, risks and planned checks. Ask for approval of that version. Keep it in draft status until approved. If edits are prohibited, present the draft in chat and identify unsaved work.

After approval, use `plan-roadmap` for any authorized update to **Plan approved**. Follow `handoff` at meaningful checkpoints, before waiting for approval and before the closing reply. Record the revision, pending decisions, restrictions and exact next action in `research/SESSION.md`. Keep one `research/SESSION-LOG.md` entry for the shared interview and planning chat.

If approved, prepare a next-chat prompt for task breakdown using the approved specification and plan. Otherwise keep the next action on resolving the pending decision. Stop here. Never start the next assignment automatically. Each commit, push and merge requires separate explicit approval.

# Product requirements — [Project name]

<!-- Use for PRD.md after approval of research/notes/project-discovery.md. Replace prompts with confirmed information. Use the project’s existing IDs when revising. Keep solutions, detailed feature plans and task lists in their own documents. -->

**Revision** [Version and date]  
**Status** Draft  
**Approval** [Pending approval of this exact revision]  
**Source** `research/notes/project-discovery.md` — [Approved revision]  
**Related decisions** [Relevant IDs in research/DECISIONS.md]

<!-- These paths are relative to the generated document. Link each confirmed source when drafting. Use the actual path for an existing project. -->

## Problem, users and goals

[Summarize who faces the problem, what makes it difficult today and what should improve. Identify the main user and other affected roles.]

**Smallest Useful Outcome**  
[Carry forward the confirmed outcome from discovery. If it has changed, resolve the difference with the user first.]

## Scope and constraints

- **In scope.** [Which agreed capabilities belong to the project?]
- **Out of scope.** [Which responsibilities are excluded? Keep unapproved ideas outside the requirements.]
- **Constraints.** [State agreed limits such as budget, time, available data or platform restrictions.]

### Requirement scope

Assign exactly one scope label to every functional and non-functional requirement.

| Label | Meaning |
| --- | --- |
| **First version** | Essential to deliver the Smallest Useful Outcome, including any quality or safety condition it depends on. |
| **Later** | Required for the approved project, but the first version can deliver its agreed outcome without it. |

Keep suggestions in discovery notes or the handoff until the roadmap exists. Then list them once under **Future improvements**. Record unresolved scope decisions under **Open questions** and confirm them before approving the affected requirements. Keep milestone order and dates in `ROADMAP.md`.

<!-- If one requirement mixes essential and deferrable behaviour, separate the outcomes and give each its own ID. Replace each scope prompt with one agreed label. -->

## Functional requirements

[What must the product let people do? Describe one observable behaviour per row. Include agreed failure behaviour where relevant.]

| ID | Required behaviour | Scope | Source |
| --- | --- | --- | --- |
| FR-001 | [Who can do what, under which conditions, with what result?] | [First version / Later] | [Discovery section or decision ID] |

## Non-functional requirements

[How well must the product work? Include only agreed quality requirements, such as accessibility, reliability, privacy or performance. Use observable conditions and confirmed targets.]

| ID | Quality requirement and conditions | Scope | Source |
| --- | --- | --- | --- |
| NFR-001 | [What must hold true, and when?] | [First version / Later] | [Discovery section or decision ID] |

## Success measures

| Agreed outcome | What would demonstrate success? | Related requirement IDs |
| --- | --- | --- |
| [Smallest Useful Outcome] | [Observable result or agreed measure] | [IDs] |

[Cover each project goal. Record missing measures under Open questions. These are planned checks. Record actual results during verification.]

## Assumptions and risks

[Identify assumptions that still need evidence, what could go wrong, the impact and how to check or reduce the risk.]

## Module overview

Pending the module discussion.

<!-- Leave this pending in the first PRD. When the user requests the module discussion, agree on the complete set of modules, what each owns and excludes, their interactions and the requirements each covers. Flag gaps or overlaps. Present the revised PRD for approval before preparing individual module records. -->

## Open questions

[State each unresolved decision, which requirement it affects and whether it blocks approval. If nothing remains open, write “None”.]

## Revision history and approval

| Revision | Date | Change and reason | Affected IDs | Approval |
| --- | --- | --- | --- | --- |
| [Version] | [Date] | [Summary] | [IDs] | [Pending or confirmed approval and date] |

<!-- Preserve approved revisions and retired IDs. Check that every requirement has one scope label and a source, every in-scope decision is covered and all conflicts are resolved or flagged. Obtain approval for this revision before moving on. -->

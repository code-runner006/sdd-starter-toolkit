---
name: write-requirements
description: Draft, review or revise a project PRD, one module PRD or one feature specification from approved decisions. Use the matching project template, connect requirements across levels, check that behaviour is testable and get approval for the exact revision. Use after discovery or a requirements interview, or when the user requests a requirements update.
---

# Write requirements

Work on one requested document at a time. Describe what users need, what the product must do and how someone can tell whether it works. Keep technical design, task breakdown and coding in their assigned stages.

## 1. Identify the assignment

Read `AGENTS.md` and `research/SESSION.md` if present. Check the target file, its current approval status and the documents listed for the selected level. Use project-relative paths. Follow existing file names and IDs when revising.

| Requested output | Required context | Template |
| --- | --- | --- |
| Project PRD in `PRD.md` | Approved discovery record in `research/notes/project-discovery.md` and confirmed project decisions | `templates/prd-template.md` |
| One module PRD in `prd/NN-module-name.md` or the shared record in `prd/00-foundation.md` | Approved project PRD, approved module list and boundaries, relevant parent requirements and neighbouring modules | `templates/module-prd-template.md` |
| One feature specification in `specs/<module>/<ID>-<feature>/spec.md` | Relevant approved project and module requirements, architecture constraints, feature entry in `ROADMAP.md` and approved `research/notes/<ID>-requirements-interview.md` | `templates/spec-template.md` |

Replace example names and IDs with verified project values. If the level or target is unclear, ask one focused question and recommend a choice. If a prerequisite is missing, explain what depends on it. Work only on portions supported by evidence. If a template is missing, offer a labelled outline in chat and flag the missing file.

## 2. Establish the source of each requirement

- Use the approved record and explicit user decisions. Link each new requirement to a source section, parent ID or approved decision. Record important decisions according to `research/DECISIONS.md`.
- Separate confirmed needs, suggestions, rejected options and open questions. Keep suggestions outside the requirements until accepted. Never invent features, users, deadlines, priorities, numerical targets or approval dates.
- Check for conflicts with approved documents. Quote or summarize the conflicting statements, identify affected IDs and explain the consequence. Ask one question with a recommendation and wait before changing the disputed point.
- Use `project-interview` for missing decisions. Continue the assigned feature interview and its specification in the same chat when possible. Avoid repeating settled questions. A confirmed interview permits drafting only within the assigned scope. Request approval of the document separately.
- Use `research` for factual gaps. Keep quick checks narrow. Obtain approval before detailed work unless already explicitly requested, and separate permission before using a background agent. Treat research findings as evidence. The user decides what becomes a requirement.

## 3. Apply the selected template

### Project PRD

Capture the problem, intended users, goals, user-visible behaviour, quality requirements, constraints, scope, exclusions, success measures, assumptions and risks. Assign stable IDs such as `FR-001` for behaviour and `NFR-001` for quality requirements. Give each requirement one scope label, **First version** or **Later**. Both stay required. Keep optional ideas separate. Flag missing success measures as open questions.

Leave the module overview pending until the user requests the module discussion. At that step, propose the complete list of modules with ownership, boundaries, interactions and gaps. Get agreement on the boundaries before drafting any module PRD. Obtain approval of the revised module overview in the project PRD before drafting a module document. Never generate all module files automatically.

### Module PRD

For a rule shared by several modules, link to its approved project requirement. If shared details need a home, use the same module template for one assigned `prd/00-foundation.md`. Keep feature ownership with the actual module. Reuse shared IDs and skip empty foundation documents. For an ordinary module, follow the instructions below.

Cover only the selected module. Describe its purpose, responsibilities, exclusions, inputs, outputs, interactions, dependencies, constraints and completion conditions. Assign module requirements such as `AU-01` and link them to project IDs. List the known features and observable outcomes for this module. Check for duplicated responsibilities and unowned work across modules. Keep feature order and progress in `ROADMAP.md`.

### Feature specification

Reuse the roadmap's feature ID, such as `AU-001`. Connect the feature to its module requirements and approved interview. Cover the user goal, normal behaviour, inputs, outputs, edge cases, failure behaviour, relevant quality constraints, dependencies and exclusions.

Give each acceptance criterion a stable local ID such as `AC-01`. Reference it outside the feature as `AU-001/AC-01`. Use Given–When–Then by default. A simple sentence works when the starting condition, action and observable outcome remain clear. Cover each agreed behaviour with at least one check. Preserve approved constraints. Leave implementation choices and test design for the technical interview and `plan.md`.

## 4. Check consistency before presenting the draft

1. Follow the target template's headings, metadata and revision history. Give each requirement a single clear meaning. Use consistent terms across documents.
2. Verify every referenced ID exists and belongs to the intended level. Preserve IDs across wording changes. Retire removed IDs without reusing them. Identify uncovered parent requirements when relevant to the assignment.
3. Check both directions. Each child requirement must have approved support, and every in-scope decision must appear in the draft or have a documented reason for deferral. Check for missing error cases, vague wording, contradictions and untestable claims.
4. Replace ambiguity with an agreed observable condition. For example, if the only instruction is “load quickly,” ask which screen, conditions and time limit matter, one question at a time. Never invent a performance target.
5. Explain what remains unresolved. Flag blockers before asking for approval. Clearly distinguish a document review from executed software tests.

### Example of connected requirements

Assume the user has approved the following behaviour for a sample calculator. Use these examples only to understand the relationship between levels.

| Level | Example |
| --- | --- |
| Project `FR-001` | A student can check whether a target CGPA is achievable. |
| Module `CG-01` | The calculator evaluates the target against the highest CGPA the student can still earn. Parent `FR-001`. |
| Feature `CG-001` | Show the highest achievable CGPA when the requested target is out of reach. Parent `CG-01`. |
| Criterion `CG-001/AC-01` | Given a highest achievable CGPA of 3.60, when the student checks a target of 3.80, the result says the target is unreachable and shows 3.60. |

## 5. Review, revise and hand off

- For a new document, present the draft, its sources, checks and unresolved points. Use draft status until the user explicitly approves that version. When revising an approved file, show the proposed changes and affected documents first. Preserve the approved version until the user accepts the revision.
- For a change request, distinguish a defect against existing requirements, a change to existing behaviour and a new feature. Keep a defect tied to the approved spec. Propose linked updates for changed behaviour. Route a new feature through its own approved roadmap entry, ID and interview.
- Record approved revisions with the actual date, changed IDs and reasons. For a feature, record **Specification approved** in the roadmap when authorized. Respect document-specific approvals. Never publish to an issue tracker or start implementation automatically. Obtain separate explicit approval for each commit, push and merge.
- Follow `handoff` at meaningful checkpoints and before the closing reply. Track the exact target, version, approval state, unresolved question and next action in `research/SESSION.md`. Keep one `research/SESSION-LOG.md` entry per closed session, even when an interview and a draft share the chat. If edits are prohibited or unavailable, return the proposed text in chat and name any unsaved work.

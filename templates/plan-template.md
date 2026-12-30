# Implementation plan for [feature ID] — [feature name]

| Field | Value |
| --- | --- |
| Module and milestone | [module, milestone ID and intended outcome] |
| Plan version and date | [revision and date] |
| Status | Draft |
| Approved specification | [path and revision] |
| Approved technical interview | [path and revision] |
| Supporting references | [module PRD, architecture, dependencies and decision IDs] |

## Goal and approach

[Describe the approved outcome, chosen solution, significant alternatives and why this approach fits the current milestone.]

## Existing code and reuse

[Identify inspected files, relevant functions, interfaces, tests and reusable behaviour. Distinguish observed facts from assumptions and proposed additions.]

## Planned changes

| File or area | Action and exact scope | Reason and linked criterion or decision |
| --- | --- | --- |
| [path or area] | [create or modify, affected functions or classes] | [reason and ID] |

## What Must Remain Unchanged

Changes outside the approved scope require explicit approval. Before crossing a boundary, explain why, propose the smallest adjustment and wait for a decision.

| Protected behaviour, interface or boundary | Why it matters | Check and expected result |
| --- | --- | --- |
| [specific item to preserve, including within shared files] | [impact of a change] | [how to prove the item is preserved] |

## Dependencies, data and integration

[Describe the affected modules, interfaces, storage changes and compatibility requirements. Identify prerequisites and any migration or recovery steps.]

## Security and privacy

[Describe applicable access rules, sensitive data, validation and relevant failure cases.]

## Implementation sequence

[Give the high-level order and the reason for each dependency. Leave the detailed task breakdown for its own review.]

## Test strategy

**Approved testing decisions**  
[Reference the approved feature technical interview record and revision. Identify the permitted test environment, data and any restrictions.]

| Criterion or protected item | Behaviour and test interface | Method, input and action | Expected result |
| --- | --- | --- | --- |
| [Criterion ID such as AC-01 or protected item] | [planned or existing behaviour and where it is observed] | [automated or manual, starting conditions and action] | [observable outcome from the approved requirement] |

[Cover agreed failure cases and integration checks. Link to What Must Remain Unchanged for protected items. Explain any approved manual checks and their steps. Flag any conflict with the approved interview before requesting plan approval.]

## Risks and open questions

[List risks, mitigations, unresolved choices and which items block approval. Keep optional enhancements outside the plan.]

## Revision history and approval

| Revision | Date | Changes and rationale | Approval state and evidence |
| --- | --- | --- | --- |
| [version] | [date] | [summary and relevant decisions] | Draft, awaiting review |

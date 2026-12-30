# Feature specification — [Feature ID] [Feature name]

<!-- Create specs/<module>/<ID>-<feature>/spec.md for one selected feature after approval of research/notes/<ID>-requirements-interview.md. Use project-relative paths and replace placeholders with confirmed information. Keep implementation details, test design and task breakdown in their later stages. -->

**Module** [One module that owns this feature]  
**Roadmap** [Feature ID and milestone from ROADMAP.md]  
**Parent requirements** [Relevant module and project requirement IDs, including applicable quality requirements]  
**Sources** [Approved requirements interview path and revision, decisions and relevant architecture constraints]  
**Revision and date** [Version and date]  
**Status** Draft  
**Approval** [Pending approval of this exact revision]

## User goal and scope

- **User and outcome.** [Who needs this capability, what do they need to accomplish and why does it matter?]
- **In scope.** [Which behaviours will this feature deliver?]
- **Out of scope.** [Which related behaviours are excluded, deferred or covered by another feature? Reference related IDs where known.]

## Expected behaviour

[Describe the main path from the user's perspective. Include only conditions and outcomes that have been agreed.]

1. **Starting conditions.** [What must already be true? Who may perform the action?]
2. **Action and inputs.** [What triggers the feature? What information is required or optional?]
3. **Result.** [What can the user observe? What changes, and what must remain unchanged?]

### Edge cases and failures

[Describe relevant boundary conditions, invalid inputs, unavailable dependencies or denied actions. State the expected response, any effect on existing data and how the user can recover. Flag unknown outcomes under Open questions.]

## Dependencies and constraints

- **Related features.** [Reference IDs and describe what each supplies. Keep related features in their own module records.]
- **Rules and quality requirements.** [Link applicable requirements and decisions. Describe the observable conditions that must hold, including relevant privacy, accessibility or performance constraints.]

## Acceptance criteria

<!-- Cover every agreed behaviour, including relevant failures and protected outcomes. Give each distinct outcome one criterion and an approved source. Use one sequence of stable IDs across both formats. Retire removed IDs. Use AC-01 locally and a full reference such as AU-001/AC-01 elsewhere. -->

[Use Given–When–Then by default, especially when the outcome depends on the starting state or a sequence of actions. For a simple behaviour, use one sentence if the condition, action and result are equally clear. Keep only the formats you use and state each criterion once.]

| ID | Given — starting condition | When — action | Then — observable outcome | Source |
| --- | --- | --- | --- | --- |
| AC-01 | [Relevant starting state] | [Action or event] | [Specific result someone can check] | [Requirement or decision ID] |

- **AC-02** — [Describe the starting condition, action and directly observable result in one sentence.] **Source** [Requirement or decision ID]

[Add a concrete example only when ambiguity or complexity warrants it. Record expected behaviour here. Choose how to test it in the technical interview.]

## Open questions

[Identify unresolved decisions, affected criteria and whether they block approval. Keep suggestions separate from agreed requirements. Write “None” if everything is settled.]

## Revision history and approval

| Revision | Date | Change and reason | Affected IDs | Approval |
| --- | --- | --- | --- | --- |
| [Version] | [Date] | [Summary] | [IDs] | [Pending or confirmed approval and date] |

<!-- Check that each criterion has an approved source and every agreed behaviour is covered. Resolve contradictions or flag them before requesting approval of this exact revision. Spec approval leaves technical planning for its own assignment. -->

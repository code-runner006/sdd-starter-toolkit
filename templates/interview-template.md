# Interview record — [Project or feature name]

<!-- Use once per assigned interview under research/notes/. Choose the matching path and keep only its stage-specific section.
Project technical: project-technical-interview.md
Feature requirements: <ID>-requirements-interview.md
Feature technical: <ID>-technical-interview.md
For project discovery use templates/discovery-template.md instead. -->

**Interview** [Project technical / Feature requirements / Feature technical]  
**Project and feature ID** [Project name and feature ID if applicable]  
**Revision and date** [Version and date]  
**Record status** Draft  
**Confirmed summary** [Reference to the user's confirmation]  
**Inputs** [Relevant approved records, revisions and evidence]  
**Document to prepare next** [ARCHITECTURE.md, spec.md or plan.md for the selected stage]

<!-- Ask one question at a time with a recommendation and a short reason. Skip settled choices. Confirm the summary before preparing this record. Keep meaningful decisions, omit transcripts and sensitive details, and label assumptions. -->

## Objective and boundaries

[What decision does this interview need to settle? What outcome matters to the user? What is outside this assignment?]

## Decisions and reasons

| Question or issue | Agreed answer | Why it matters | Alternative or trade-off |
| --- | --- | --- | --- |
| [One meaningful choice] | [Confirmed decision] | [Reason and effect] | [Relevant alternative and why it was set aside, if any] |

[Link important decisions to their IDs in `research/DECISIONS.md` and evidence in `research/RESOURCES.md`. Leave unresolved items under Open questions.]

<!-- Practical examples are conditional in all three interview types. Use one only when a decision has more than one reasonable interpretation or its complexity makes the consequences hard to understand. Skip it for straightforward choices. Omit the example block entirely if there is no such decision. An example becomes a requirement only when the user agrees. -->

**Practical example (only when needed)**  
[Name the decision it clarifies. Use fictional data to describe the starting situation, the action and the expected result. Record what the user confirmed. Leave disputed details under Open questions.]

## Project technical interview

- **Architecture and technology.** [Agreed design, module interactions, data flow, storage, interfaces and dependencies.]
- **Constraints.** [Security, privacy, cost, hosting, maintenance and team experience that affected the decision.]
- **Git workflow.** [Agreed branches and merge targets. Explain whether module branches are useful and how working changes reach the integration branch.]
- **Project checks.** [How will the team test the first complete user journey and protect quality across modules?]

## Feature requirements interview

- **User goal.** [Who needs this feature and what should they be able to accomplish?]
- **Behaviour.** [Inputs, normal behaviour, visible results, edge cases, failure behaviour and exclusions.]
- **Acceptance conditions.** [What could someone observe to tell that each agreed requirement is met? Reference module requirements. Leave implementation choices for the technical interview.]

## Feature technical interview

- **Approach.** [How will the feature fit the existing design? Identify reusable code, affected modules and interactions, constraints and risks.]
- **What Must Remain Unchanged.** [List existing behaviour, interfaces and boundaries that must be preserved.]
- **Test strategy.** [Record the agreed environment and permitted data or services. Cover every acceptance criterion and protected item. Include important failure paths and integration checks.]

| Criterion ID or protected item | Input or starting state | Where and how to check | Expected result |
| --- | --- | --- | --- |
| [AC-01 or named boundary] | [Representative case] | [Automated test or reproducible manual steps] | [Observable result] |

[Explain any manual exception, limitation or approval needed. These are planned checks. Pass the confirmed strategy to the feature plan.]

## Open questions and deferred decisions

[For each unresolved item, state what depends on it, whether it blocks this stage and how to resolve it. Keep suggestions separate from approved scope. Write “None” if everything is settled.]

## Approval and revision history

| Revision | Date | Change and reason | Record approval |
| --- | --- | --- | --- |
| [Version] | [Date] | [Initial record or revision details] | [Pending or confirmed approval and date] |

<!-- Present the record for approval of this exact revision. Summary confirmation, interview record approval and approval of the next document are separate decisions. Draft the next document only after record approval and when assigned. -->

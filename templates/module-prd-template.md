# Module requirements — [Module name]

<!-- For an assigned shared record at prd/00-foundation.md, name the affected modules. Reuse approved parent IDs. Give additional shared requirements stable IDs. Omit the feature list and any irrelevant prompts. Keep each feature with one owning module. -->

<!-- Use for one assigned prd/NN-module-name.md after approval of PRD.md and the module boundaries. Fill from agreed decisions and existing evidence. Keep detailed feature specifications, schedules, technical design and tasks in their own records. -->

**Module** [Agreed name and short code]  
**Revision** [Version and date]  
**Status** Draft  
**Approval** [Pending approval of this exact revision]  
**Parent** Project requirements `../PRD.md` — [approved revision and relevant IDs]  
**Related records** [Shared requirements, neighbouring modules and decision IDs, where relevant]

<!-- These paths are relative to the generated document. Link each confirmed source when drafting. Use the actual path for an existing project. -->

## Purpose and boundaries

- **Purpose.** [Who benefits from this module and what result does it provide?]
- **Owns.** [Which responsibilities and decisions belong here?]
- **Outside this module.** [What belongs elsewhere? Name the responsible module where known.]

## Module requirements

[Describe each observable responsibility once. Give it a stable requirement ID, such as AU-01 for Authentication. Link each row to the approved project requirements that justify it.]

| Requirement ID | Required behaviour or quality | Parent IDs | Scope |
| --- | --- | --- | --- |
| [AU-01] | [When this condition holds, what must the module do?] | [FR-001, NFR-001] | [First version / Later] |

<!-- Use the scope definitions in PRD.md. Check shared requirements in prd/00-foundation.md when applicable. Flag conflicting or missing parent decisions instead of guessing. Preserve IDs when revising and never reuse retired IDs. -->

## Known features

Each feature belongs to one module. List only this module's features here. Describe each distinct user outcome once. Use the feature name until a stable ID exists, then include that ID. Keep scheduling and progress in `ROADMAP.md`.

| Feature name and ID if assigned | User-visible result | Module requirement IDs |
| --- | --- | --- |
| [Name] | [What can the user accomplish?] | [IDs] |

<!-- If the same feature needs edits in another module, keep one specification, plan and task list in the feature's own folder. Cover cross-module edits and protected behaviour in that plan. Reuse shared functionality. Changes in another module alone do not justify an additional feature. -->

## Inputs, outputs and dependencies

Link related features through their dependencies. When different modules deliver distinct user actions, each module lists its own feature. Reference the other feature by name or ID below and explain what they exchange. Keep the feature description in its own module.

| Local feature | Related feature, module or service | Input and source | Output and recipient | If unavailable |
| --- | --- | --- | --- | --- |
| [Name or ID] | [Reference and reason for the dependency] | [What arrives and from whom?] | [What is sent and to whom?] | [Agreed response or open question] |

**Constraints**  
[Link applicable project and shared rules. State any additional approved limits on this module.]

## Completion conditions

[Describe what would demonstrate that each in-scope responsibility works. Include required interactions and relevant failure cases. Distinguish first-version checks from later obligations. These are expected outcomes. Record actual verification results separately.]

## Open questions

[Identify unresolved dependencies, unclear ownership, missing requirements or conflicts. Explain what each issue blocks. Write “None” if all are resolved.]

## Revision history and approval

| Revision | Date | Change and reason | Affected IDs | Approval |
| --- | --- | --- | --- | --- |
| [Version] | [Date] | [Summary] | [IDs] | [Pending or confirmed approval and date] |

<!-- Check every module requirement against the approved project scope. Verify that each assigned responsibility is covered, each feature links to a requirement and appears in only one module’s feature list. Request approval for this module revision only. -->

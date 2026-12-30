# System architecture — [Project name]

<!-- Prepare ARCHITECTURE.md after approval of the module boundaries, relevant requirements and project technical interview record. Fill from evidence and agreed decisions. Replace prompts and remove inapplicable sections. Always retain the overall architecture diagram. For a small project, keep each applicable section brief. -->

**Revision** [Version and date]  
**Status** Draft  
**Approval** [Pending approval of this exact revision]  
**Design scope** [New project, existing system or selected change]  
**Sources** Project requirements `PRD.md` · Module requirements `prd/` · Technical interview `research/notes/project-technical-interview.md` · Decisions `research/DECISIONS.md`

<!-- These paths are relative to the generated document. Link each confirmed source when drafting. Use the actual path for an existing project. -->

## Core journey and system overview

[Identify the user, what they do and the observable result that delivers the Smallest Useful Outcome. Link the relevant requirement IDs. Briefly distinguish later capabilities that affect the design.]

### Overall architecture diagram (required)

[Show how the main user reaches the agreed outcome. Include the relevant modules, external services and data stores. Label important exchanges and show where access rules change. Distinguish existing parts from proposed changes.]

<!-- Use Mermaid by default. Replace this illustrative flow with the project's actual design. Remove any elements the project does not use. Keep one readable overview, even for a small project. -->

```mermaid
flowchart TD
    User --> Interface
    Interface --> Validation
    Validation --> Correction
    Validation --> Processing
    Processing --> Storage
    Processing --> Confirmation
```

<!-- Add a focused diagram beside the relevant section only when complexity makes an important decision difficult to understand from the overview and text. Examples include data flow, database relationships, sequences or deployment. State what it clarifies. -->

### Walkthrough

[Follow one request from the user's action to the visible result. Explain which component handles each step, what data changes and what happens if a key step fails.]

## Current system and proposed changes

<!-- For an existing system only. Check relevant code, configuration and tests. Consider retaining the current design. Mark anything unverified. -->

| Observed behaviour and evidence | Approved expectation | Gap and impact | Proposed change or reason to keep it |
| --- | --- | --- | --- |
| [Project-relative path and symbol, test or observation] | [Requirement ID] | [Who is affected and how?] | [Smallest justified change] |

[Identify behaviour and interfaces to preserve. Explain compatibility, migration, checks and recovery if a change fails.]

## Technology choices

| Need | Chosen approach | Why it fits | Alternative and trade-off | Decision ID |
| --- | --- | --- | --- | --- |
| [Requirement or constraint] | [Technology or design] | [Benefit and cost] | [Other option and main drawback] | [Reference] |

[Include material assumptions about budget, hosting, team experience, time or maintenance. Flag uncertain costs and unresolved choices.]

## Modules and interactions

| Module and requirements link | Responsibility | Inputs and dependencies | Outputs and guarantees | Failure handling |
| --- | --- | --- | --- | --- |
| [Module] | [What it controls] | [What it needs and from whom] | [What others can rely on] | [How failures are handled] |

[Explain how modules coordinate on the core journey and reuse shared functionality. Link each feature to its own module. Keep detailed feature requirements in their original records.]

## Data and interfaces

- **Data.** [What information matters? Who may create, read or change it? Identify where it is stored, if anywhere, and how long it is needed.]
- **Interfaces.** [For each important exchange, describe the caller, allowed inputs, expected result and errors. Link an existing contract if available.]
- **Consistency.** [How do affected modules use the same information? Identify any compatibility constraints.]

## Security and privacy

[Identify sensitive data and where it crosses a permission boundary. Describe how access is checked, input is validated, secrets are protected and failures are contained. Use no real credentials or personal data.]

## Project structure and delivery

[Explain the main folders, entry points and conventions. Describe the intended environment, configuration, deployment or local setup, and recovery steps. Link to existing instructions where possible.]

## Integration and verification

| Requirement IDs | Scenario | Expected observable result | How to check |
| --- | --- | --- | --- |
| [IDs] | [First complete journey across modules] | [Result visible to the user] | [Early integration check or existing test] |
| [IDs] | [Relevant failure or denied action] | [Safe outcome and what must remain unchanged] | [Check or test reference] |

[Describe the earliest point at which the connected modules can be checked together. Clearly distinguish planned checks, design walkthroughs and tests actually run. Keep the feature sequence in ROADMAP.md and implementation details in each feature's plan.md.]

## Risks and open decisions

[Flag missing requirements, unclear responsibility, circular dependencies, unexpected costs or other unresolved risks. For each, state the impact, recommended next step and whether it blocks approval.]

## Revision history and approval

| Revision | Date | Change and reason | Affected records | Approval |
| --- | --- | --- | --- | --- |
| [Version] | [Date] | [Summary] | [Requirement and decision IDs] | [Pending or confirmed approval and date] |

<!-- Before approval, verify that the overview is present, project-specific and readable. Check that diagrams, walkthrough, responsibilities and interfaces agree on both normal and failure paths. Update affected diagrams with each approved design change. Remove obsolete details. Obtain approval of this exact revision before replacing an approved design. Leave implementation and roadmap planning for their own assignments. -->

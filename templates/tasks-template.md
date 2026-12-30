# Tasks for [feature ID] — [feature name]

| Field | Value |
| --- | --- |
| Module and milestone | [module, milestone ID and outcome] |
| Breakdown revision and date | [version and date] |
| Approval status | Draft |
| Approved specification | [spec.md path and revision] |
| Approved plan | [plan.md path and revision] |
| Related records | [roadmap entry, decision IDs or verification findings] |

## Feature outcome and scope

[Briefly describe the approved user outcome, exclusions and feature-level prerequisites. Identify the current blocker if any.]

## Execution order

Use one row per task. Keep progress here using Pending, In progress, Blocked or Complete. Replace [feature ID] with the roadmap ID, for example `AU-001-T01` for task 1. Reference prerequisite IDs only when a task needs their results.

| Order | Task ID | Observable outcome | Direct prerequisites | Status | Blocker or evidence |
| --- | --- | --- | --- | --- | --- |
| 1 | [feature ID]-T01 | [result] | [IDs or None] | Pending | [reason, link or —] |

## Coverage

Include every acceptance criterion and each protected item from the plan. Link to all relevant tasks. Identify checks that also require independent verification of the integrated feature.

| Criterion ID or protected item | Task IDs | Check and expected result | Feature-level check |
| --- | --- | --- | --- |
| [Criterion ID such as AC-01 or exact boundary] | [IDs] | [observable result] | [integration check if needed] |

## Task details

Repeat the following block for each task. Replace prompts with feature-specific content. Keep the execution order table as the single source of task status.

### [feature ID]-T01 — [one observable behaviour]

**Objective**  
[Given a starting condition, describe the action and expected result.]

**References and prerequisites**  
[Link acceptance criteria, the relevant plan section and any corrective finding or original blocker with its return point. Explain what each prerequisite supplies. Justify any separate foundation task.]

**Allowed changes and instructions**  
[List the specific files or areas, relevant functions and short implementation steps. Include the associated tests.]

**What Must Remain Unchanged**  
[Name the protected behaviour, why it matters and how to check it. Include any limits within shared files.]

**Out of scope**  
[Identify adjacent work to leave alone and circumstances requiring approval before continuing.]

**Test and completion checks**

- [ ] [Confirm the task is approved, dependencies are met and the correct branch or agreed snapshot is active.]
- [ ] [Identify the test and expected initial failure, or justify a manual check and provide its steps.]
- [ ] [Describe the smallest permitted change and observable passing result.]
- [ ] [Name checks for protected behaviour, errors and nearby functionality. Repeat affected checks after any cleanup.]
- [ ] [State the exact completion condition and evidence required before reporting success.]

**Execution evidence**  
Pending. During implementation, record changed files, checks actually run, results, skips, blockers and remaining work. Record any approved commit separately. If interrupted, identify the exact next check.

## Independent feature verification

[Identify the scenarios to verify across completed tasks in a fresh chat. Link the eventual verification report. Leave verification results open until performed.]

## Revision history and approval

| Revision | Date | Changes and reason | Approval evidence |
| --- | --- | --- | --- |
| [version] | [date] | [summary and affected IDs] | Draft, awaiting review |

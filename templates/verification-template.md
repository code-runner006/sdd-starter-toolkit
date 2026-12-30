# Verification and code review for [feature ID] — [feature name]

<!-- Use one report per feature. Replace placeholders and remove unused sections and instructions. For a light review, keep the summary, concise evidence and next action. Preserve earlier review results on re-verification. -->

## Review [number] — [date]

**Reviewed state** — [base, branch, commit and local changes, or exact snapshot]  
**Approved inputs** — [spec, plan and task revisions, applicable standards]  
**Depth** — [Light or Detailed and a short reason]  
**Feature behaviour** — [Verified / Incomplete / Needs correction]  
**Code quality and standards** — [Verified / Incomplete / Needs correction]  
**Overall** — [Verified / Incomplete / Needs correction and main reason]

### Evidence

<!-- Cover every acceptance criterion, each protected item, the integrated journey and required project checks. Combine related checks when their outcomes remain clear. Identify fresh and reused evidence. Include the environment when it affects the result. -->

| Criterion, protected item or check | Expected | Observed | Result | Evidence or missing step |
| --- | --- | --- | --- | --- |
| [Criterion ID such as AC-01 or integrated journey] | [user outcome] | [actual result] | [Passed / Failed / Blocked / Not run] | [command, manual steps or prior evidence reference] |
| [What Must Remain Unchanged item] | [protected result] | [actual result] | [result] | [source] |

**Code reviewed** — [changed paths, relevant callers and tests, rules checked and observations supporting the verdict]

<!-- Repeat the evidence rows for relevant risks. A confirmed failure takes priority over missing evidence. Only two Verified verdicts allow an overall Verified result. -->

### Findings and outstanding checks

<!-- Omit when empty. Use one entry per problem. Link checks to the same finding when they share a cause. Never copy credentials or personal data into the report. -->

- **[F-01] — [Critical blocker / Required correction]** — [observed problem, impact, criterion or rule, location and reproduction evidence]. Proposed correction and check — [smallest outcome and regression check].
- **Missing evidence** — [check, why unavailable and what would resolve it].
- **Optional improvement** — [roadmap reference or brief suggestion, separate from the verdict].

### Re-verification

<!-- Include only for follow-up reviews. Retain earlier review summaries and evidence. -->

| Finding | Corrective task | Recheck and affected behaviour | Evidence and result | Status |
| --- | --- | --- | --- | --- |
| [F-01] | [task ID] | [original failure and regression checks] | [observed outcome and source] | [Open / Resolved / Reopened] |

### Next action

[Identify the missing check, proposed corrective task for approval or next integration decision. Include the exact return point if blocked. Verification alone grants no permission to merge.]

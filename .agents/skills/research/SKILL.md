---
name: research
description: Choose between a quick fact check and detailed research during project discovery, interviews, architecture, implementation or debugging. Investigate an approved question, compare options using reliable sources, and record evidence and uncertainties. Ask before expanding the scope or using a background agent.
---

# Project research

Help the user make one decision with the least research needed. Preserve the current assignment, budget and permissions. Use plain English and explain unfamiliar terms.

## 1. Check what is already known

Read `AGENTS.md` and `research/SESSION.md` if present. Identify the question, the decision it affects and any constraints. Check relevant approved documents, existing notes, code and `research/RESOURCES.md` before looking elsewhere. Reuse evidence that still applies. Recheck facts that can change, such as pricing, quotas or API support.

When another skill requests help, keep its current stage and return the findings to it. During a `project-interview`, keep the pending question open until the user decides.

## 2. Choose the research level

| Situation | Action |
| --- | --- |
| Current evidence already answers the question | Cite it and stop. |
| One narrow fact can be verified from one or two reliable sources | Run a quick check within existing permissions. Stop when answered. |
| The decision involves several alternatives, a technology stack, project feasibility, existing solutions, long-term cost or significant architectural or security consequences | Propose detailed research before starting, unless the user already requested or approved that scope. |
| A quick check uncovers conflicting evidence, missing facts or a wider question | State what is known and what remains uncertain. Pause and offer a specific detailed investigation. |

Judge the decision by its scope and consequences. A single price lookup can be quick. Estimating the total cost of several services over a year needs detailed research. Never split a large comparison into many quick checks to avoid approval.

For a quick check, give the answer, its source and any important limitation. Keep it in the current discussion unless it affects a lasting decision. Avoid creating a separate report for every lookup.

## 3. Obtain approval for detailed work

If the user already explicitly requested detailed research on a defined question, proceed within those limits. Otherwise ask one question and wait. Include the topic, why the quick check is insufficient, the proposed scope, expected result, likely usage impact and a recommendation. Explain uncertainty about quota usage. Never promise an exact cost without a reliable measurement.

> I recommend comparing two map services for typed addresses in Lahore. I would check coverage, free limits and card requirements, then give you a short comparison with sources. This will likely use more of your AI allowance than a single lookup. Should I proceed with those two services?

Accept a narrower scope, a decision based on current knowledge or a postponement. Silence leaves approval pending. If the user declines, explain any uncertainty and leave dependent decisions open where necessary. Pause before expanding an approved investigation.

- Research directly by default. Obtain separate explicit approval before launching a background agent. State its assignment and likely extra usage. If unavailable, continue directly within the approved scope.
- Use free, permitted resources. Never start a trial, enable billing, buy access or submit private project data to external services. Respect any restrictions on network access or writes.
- Approval to investigate covers research only. Leave design choices, changes to approved documents and implementation to the user's decision.

## 4. Investigate and compare

1. Give priority to the sources responsible for each fact, such as official documentation, pricing pages, standards, original studies or relevant source code. Check dates, versions, region, plan and conditions where they affect the answer.
2. Compare options against the same requirements. For a free-only project, distinguish a continuing free allowance from a trial. Verify limits, payment-card requirements and what happens when the allowance runs out. Mark unverified details as unknown.
3. Connect each material claim to its supporting URL or project path. Separate verified findings, estimates, assumptions and recommendations. When sources disagree, explain the discrepancy and how it affects confidence. If verification is unavailable, say so.
4. Stop when the approved question is answered or progress is blocked. Explain the best-supported choice, its main drawback and what would change the recommendation. If no option meets the constraints, say so plainly.

## 5. Record and return the result

For detailed research, follow existing project naming. If no convention exists, use `research/notes/<topic>.md` with a short descriptive filename. Choose a distinct path so a new topic never replaces a discovery record, interview or unrelated note. Reference the same note when resuming. Preserve approved material and avoid duplicate reports.

Keep the note concise and include the following.

- Date checked, question, approved scope, relevant project or feature IDs and constraints.
- Findings with sources beside each claim, plus a comparison when useful.
- Recommendation, trade-offs, unresolved facts and the decision still needed.

Add or reuse entries in `research/RESOURCES.md` for sources that matter to the project. Record the title, URL or file path, date checked, subject and link to the relevant note or decision. Record a significant choice in `research/DECISIONS.md` only after the user approves it, following the project's ID convention. Never treat the recommendation as the decision.

Follow `handoff` for checkpoints, interruptions and closure. Preserve the approved scope, sources checked, unfinished checks and any pending approval in `research/SESSION.md`. When assisting another task, return to that task without creating a second session log entry. For a standalone research session, save the handoff before the closing reply and append one entry to `research/SESSION-LOG.md`.

If the user requests read-only work or writes are unavailable, provide the findings and citations in chat and identify anything unsaved. Never claim an unavailable action succeeded. Do not move to another development stage, publish findings or perform Git operations on the strength of research approval.

---
name: project-interview
description: Conduct or resume a project discovery, project technical, feature requirements, or feature technical interview. Ask one question per turn with a recommendation, then document the confirmed outcome using the project's templates. Use when the user requests an interview or asks to clarify an idea, requirements, or technical choices through discussion.
---

# Project interview

Help the user make one informed decision at a time. Stay within one assigned interview. Keep the assigned interview and associated document review together except for discovery. The project PRD gets its own chat. Leave product code untouched.

## Start with the project

1. Read `AGENTS.md` and `research/SESSION.md` if present. Check the current branch, working changes and interview status when resuming. Preserve work already in progress.
2. Identify the requested stage, module and feature from the assignment and approved records. For a feature interview, use the existing feature ID from `ROADMAP.md`. Project interviews can precede the roadmap. If the stage is unclear, propose the best fit with a reason and ask just that question.
3. Load only the relevant approved documents, decisions, templates and existing code. Check whether previous decisions still apply. If two sources disagree, show the conflict and ask for a resolution before relying on either.
4. Identify unresolved decisions and their dependencies. Start with the choice that will clarify the most important remaining questions. Skip points the user or project has already settled.

## Choose one stage

All file paths below are relative to the project root. Replace `<ID>` with the feature ID. For feature work, use the folder identified in the roadmap under `specs/<module>/<ID>-<feature>/`.

| Interview | Evidence and questions | Record and associated document |
| --- | --- | --- |
| Project discovery | Start with the original idea. Explore the problem, intended users, current alternatives, evidence of need, scope, cost limits, feasibility, risks and exclusions. | Use `templates/discovery-template.md` for `research/notes/project-discovery.md`. Leave the main PRD for its own assignment. |
| Project technical | Read the approved `PRD.md` and relevant module documents in `prd/`. Explore technology choices, data flow, integration, security, testing, hosting, maintenance and costs. | Record the interview in `research/notes/project-technical-interview.md`. Use `templates/architecture-template.md` for `ARCHITECTURE.md`. |
| Feature requirements | Read the relevant project and module requirements, roadmap entry and dependencies. Clarify the user's goal, observable behaviour, inputs, outputs, edge cases, failures, exclusions and testable acceptance criteria. Defer implementation choices. | Record the interview in `research/notes/<ID>-requirements-interview.md`. Use `templates/spec-template.md` for the feature's `spec.md`. |
| Feature technical | Read the approved feature spec, architecture and relevant code and tests. Explore reuse, integration, design options, risks and a test strategy for each acceptance criterion. Surface proposed scope changes separately. | Record the interview in `research/notes/<ID>-technical-interview.md`. Use `templates/plan-template.md` for the feature's `plan.md`. Leave task breakdown for its own assignment. |

Use `templates/discovery-template.md` for project discovery. Use `templates/interview-template.md` for the project technical, feature requirements and feature technical records. Follow existing project naming if a record already exists. Flag missing prerequisites and keep dependent choices open. If a template is unavailable, offer a clearly labelled draft in chat. Never invent a prior approval.

## Confirm the Smallest Useful Outcome during project discovery

Every discovery record must include **Smallest Useful Outcome**. Identify one complete result that makes the first version useful to its intended user. Ask what the user must be able to accomplish and recommend a concrete outcome based on the discussion. If the answer is already clear, include it in the summary for confirmation instead of repeating the question.

Describe what someone could observe to tell that the outcome was achieved. Use it to distinguish essentials from improvements that can wait. Avoid inventing targets. If the outcome is unresolved, record the open question and keep discovery in draft. Obtain confirmation of the outcome and approval of the exact discovery record before handing it off for project requirements.

## Decide on module branches during the project technical interview

Inspect existing repository conventions and protections first. Preserve an established workflow unless the user approves changing it. For a new Git project, use `main` for stable milestones and `develop` for integration, with one branch per feature.

If the project has an agreed non-Git workflow, record how to identify and check an integrated snapshot. Otherwise ask whether module branches are useful if the decision is still open. Recommend branching features directly from `develop` for a small project. Recommend a shared module branch when several features need testing together or a team owns a module. Explain the extra coordination and merge work in that case.

Record the choice, reason and merge targets in `research/notes/project-technical-interview.md`. If module branches are used, agree how to integrate verified portions into `develop` as each milestone needs them. Follow the Git rules in `AGENTS.md`. Discuss Git choices without changing branches, code or repository settings. Save authorized interview records and checkpoints as usual.

## Agree on the testing strategy during the feature technical interview

Before closing this interview, agree how each acceptance criterion and each protected behaviour will be checked. Reuse existing decisions. For each unresolved choice, ask one question at a time with a recommendation and a short reason.

- Identify the point where the result is visible, such as a screen, API response or public function. Explain what the proposed test can prove and any important gap.
- Agree on representative inputs, the expected outcomes, relevant failure cases and the existing behaviour to protect. Identify checks that must run together across modules.
- Choose automated or manual checks and the permitted test environment. Explain any manual exception and record reproducible steps. Keep paid or live services outside the test setup unless explicitly authorized.

Record the agreed strategy in the feature technical interview notes and include it in the interview record presented for approval. Pass the approved choices to `plan-feature` for the Test strategy section of `plan.md`. Reopen a choice only if new evidence creates a material gap or the user requests a change.

## Run the interview

- Ask **one question per turn**. Give a recommendation and a short reason in the same message as every question, including follow-ups and approval requests. Wait for the user's reply.
- Use simple English. Explain unfamiliar terms before asking for a decision. Describe realistic options, benefits, limitations and costs when they help. Keep simple choices short.
- Check relevant code, documents and reliable primary sources for facts. Use `research` for quick checks. Obtain approval for detailed research unless already requested, and separate approval for any additional agent. Respect project permissions and cost limits. Distinguish verified facts, estimates and recommendations. If evidence is unavailable, say what is uncertain and recommend a way to check it.
- Challenge contradictions, unnecessary complexity and unrealistic assumptions with a concrete example. Explain the consequence and offer an alternative. Leave the choice to the user.
- For personal goals or facts only the user knows, recommend a useful way to answer. Never supply a preference or fact on the user's behalf.
- After each response, revise the remaining questions. If the user wants an explanation, resolve that point before moving on. Accept corrections, alternatives and explicit deferrals. Record the impact of a deferred decision.
- Treat approval as applying only to the specific choice presented. Never interpret silence as consent.

### Example turn

**Question**  
Should the calculator show the highest achievable CGPA when the student's target is impossible?

**Why it matters**  
An error alone leaves the student unsure what goal is realistic.

**Options**  
A short warning is simpler. Showing the highest achievable CGPA also gives the student a useful target.

**Recommendation**  
Show the highest achievable CGPA with a short explanation, assuming the remaining credit hours and grading scale are known.

Wait here. Let the user accept, reject, adjust or discuss the recommendation.

## Confirm and document

1. Summarize the agreed decisions, exclusions, trade-offs and remaining uncertainties. Resolve blockers one at a time. Ask the user to confirm the summary before preparing the record. If the user changes a decision, revisit only the affected points.
2. Use the current stage's template to capture meaningful answers, reasoning, alternatives and open questions. Link to evidence. Omit the full transcript and sensitive data. Show the draft and request explicit approval. Mark it approved only after the user confirms that version.
3. For the project technical and both feature interviews, use the approved record to draft the associated document in this chat when assigned. For discovery, leave the PRD to its own chat. Obtain separate approval for that document. If drafting was not requested, offer it and wait. Leave the user in control of scope.
4. Follow the project rules for recording significant approved decisions in `research/DECISIONS.md` with the next unused ID, rationale, alternatives and impact. Reference relevant sources in `research/RESOURCES.md`. Link existing records to avoid duplication. Propose changes to approved material before editing it.
5. Follow `handoff` for checkpoints and closure. Keep one session ID for the whole chat. Refresh `research/SESSION.md` and provide a copyable next-chat prompt. Log a closed or interrupted chat once in `research/SESSION-LOG.md` after checking its ID. Include the next unresolved question or approval, required file paths, constraints and current status. If writes are unavailable, give the handoff in chat and identify what remains unsaved.
6. Report changes and checks honestly. For a proposed commit, list the files, checks and proposed message first. Obtain separate explicit permission for each commit, push and merge. Stop at the agreed boundary. Never start the next development stage automatically.

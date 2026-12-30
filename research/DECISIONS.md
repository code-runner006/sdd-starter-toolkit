# Project decisions

Use this single log for important decisions the user approves across the whole project, including individual modules and features. Identify the affected scope by name or ID. Keep each entry short enough that someone joining the project can understand what was decided and why.

## When to add an entry

- Record a choice if reversing it would affect scope, user behaviour, architecture, cost, privacy, testing or work in another module. Skip routine edits and minor preferences.
- Check for an existing decision first. Reuse its ID in interviews, requirements, plans and handoffs. Keep one entry even when several modules share the same decision. Link to the detailed record or evidence instead of copying it here.
- Once the user approves the choice, record it within existing write permissions. Keep open questions in the interview or handoff and optional ideas under **Future improvements** in `ROADMAP.md`. Recording a decision grants no additional permission to implement it.

## Entry format

Use the project's existing ID convention. For a new project, start at `DEC-001` and use the next unused number. Never renumber or reuse an ID. Omit optional lines that do not apply.

```markdown
### DEC-NNN — [Short title]

**Approved** [YYYY-MM-DD] · [Session ID or reference to the user's approval]  
**Status** Active

- **Decision** — [What did the user agree to? Where does it apply?]
- **Reason** — [What problem or constraint led to this choice?]
- **Alternatives** — [Other options actually considered and why they were set aside, if any.]
- **Impact** — [What changes, what is limited and which records or checks are affected? Link relevant IDs or paths.]
- **Evidence** — [Optional source, interview section or reference in research/RESOURCES.md.]
- **Replaces** — [Earlier decision ID, if applicable.]
```

## When a decision changes

Keep the current decision active while a change is being discussed. Once the user approves a replacement, append a new entry explaining why. Link it to the earlier ID under **Replaces**. Update the earlier status to **Superseded by DEC-NNN** and preserve its original wording. Flag any affected documents and checks for review.

## Decisions

<!-- Append approved decisions below, oldest first. -->

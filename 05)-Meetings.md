# 05) Meetings

<div class="meta"><span class="pill">Minutes</span><span class="pill">Decision log</span><span class="pill">Traceability chain</span></div>

Minutes are the first link of the traceability chain: **meeting → decision → issue → board →
branch → PR → merge**. Every minute that contains a decision must produce at least one issue.
Each meeting gets its own page, named `Meeting-DD_MM_YYYY` (for example `Meeting-03_11_2026`),
created from [Meeting Template](Meeting-Template).

- [[Meeting‐23_10_2026]]
## Index of meetings

| Date | Meeting | Attendees | Decisions | Issues created | Minutes |
|---|---|---|---|---|---|
| – | Iteration 0 planning | – | – | – | *not written yet* |
| – | Architecture review | – | – | – | *not written yet* |

> Replace the rows above when the first minute is written. Keep the newest first and add the link
> to the `Meeting-DD_MM_YYYY` page in the last column.

## Minute template

The reusable page is [Meeting Template](Meeting-Template). The team also keeps the original
template as a PDF:
[Meeting Minutes Template — SESCAM Radiodiagnostics](https://github.com/user-attachments/files/34176751/Meeting.Minutes.Template.SESCAM.Radiodiagnostics.pdf).
Its content:

```markdown
# Minutes · YYYY-MM-DD · <meeting name>

**Attendees:** names
**Duration:** hh:mm
**Facilitator / note-taker:** names

## Agenda
1. …

## Decisions
| # | Decision | Rationale | Owner | Decision record |
|---|----------|-----------|-------|-----------------|
| 1 | …        | …         | …     | AD-xx in DECISIONS.md |

## Deliverables and actions
| # | Action | Owner | Due | Issue |
|---|--------|-------|-----|-------|
| 1 | …      | …     | …   | #12   |

## Blockers and risks
- …

## Next meeting
- Date, agenda draft.
```

## Rules

1. Minutes are written in the wiki **during or right after** the meeting, not days later.
2. A decision without an owner and a date is not a decision.
3. Any change to interfaces, dependencies or the module list is an architectural decision: it goes to `DECISIONS.md` and needs a PR.
4. The note-taker creates the issues and puts them on the board before the next meeting.
5. If a meeting changes the plan, [04) Agenda](04%29-Agenda) is updated in the same PR.

## Recorded decisions

| ID | Decision | Status | Date |
|---|---|---|---|
| AD-01 | Layered modular monolith | Proposed | 27/10/2026 |
| AD-02 | Modules by functional area, communicating only through interfaces | Proposed | 27/10/2026 |
| AD-03 | Replaceable adapter plus simulator for every external system | Proposed | 27/10/2026 |
| AD-04 | Integration failures are recorded and never block the system | Proposed | 27/10/2026 |
| AD-05 | Only the request module changes the request status | Proposed | 27/10/2026 |
| AD-06 | One notification service with a decoupled channel | Proposed | 27/10/2026 |
| AD-07 | Append-only, cross-cutting audit | Proposed | 27/10/2026 |
| AD-08 | One metrics engine for HU-11, HU-16 and HU-22 | Proposed | 27/10/2026 |
| AD-09 | Permissions checked on the server and in the UI | Proposed | 27/10/2026 |
| AD-10 | Images are never stored, only retrieved from the PACS | Proposed | 27/10/2026 |

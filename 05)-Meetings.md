# 05) Meetings

<div class="meta"><span class="pill">Minutes</span><span class="pill">Decision log</span><span class="pill">Traceability chain</span></div>

Minutes are the first link of the traceability chain: **meeting → decision → issue → board →
branch → PR → merge**. Every minute that contains a decision must produce at least one issue.
Each meeting gets its own page, named `Meeting-DD_MM_YYYY` (for example `Meeting-03_11_2026`),
created from [Meeting Template](Meeting-Template).

## Index of meetings

| Date | Meeting | Attendees | Decisions | Issues created | Minutes |
|---|---|---|---|---|---|
| 20/11/2026 | Meeting #5 | David, Carlos, Celia, Pablo | No specific decision recorded | – | [[Meeting-20_11_2026]] |
| 13/11/2026 | Meeting #4 | David, Carlos, Celia, Pablo, Orhan | Meet again the following week | – | [[Meeting-13_11_2026]] |
| 30/10/2026 | Meeting #3 | David, Carlos, Celia, Pablo | Summarize the documentation in 3 documents for the first deliverable | Merge documents for deliverable (David) | [[Meeting-30_10_2026]] |
| 23/10/2026 | Meeting #2 | David, Carlos, Pablo | – | Need to improve GitHub repo extructure (Celia) | [[Meeting-23_10_2026]] |
| 16/10/2026 | Meeting #1 | David, Carlos, Celia, Pablo | Role division | – | [[Meeting-16_10_2026]] |

> Keep the newest first and add the link to the `Meeting-DD_MM_YYYY` page in the last column.

## Minute template

The reusable page is [Meeting Template](Meeting-Template). The team also keeps the original
template as a PDF:
[Meeting Minutes Template — SESCAM Radiodiagnostics](https://github.com/user-attachments/files/34176751/Meeting.Minutes.Template.SESCAM.Radiodiagnostics.pdf).
The template has these sections:

1. Meeting Details
2. Attendance
3. Agenda
4. Review of Previous Action Items
5. Topics Discussed
6. Completed Since Last Meeting
7. Effort Tracking
8. New Action Items
9. Decisions
10. Risks and Blockers
11. Notes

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

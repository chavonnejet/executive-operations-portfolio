# Asana setup kit

This is an implementation specification with fictional tasks, not a live Asana export or a copy of an employer workflow.

## Load the board

1. In a **personal or authorized demo workspace**, use Asana's [CSV import](https://help.asana.com/s/article/import-csv-spreadsheets-into-projects) to create a project from [asana-import.csv](asana-import.csv). Preview the mapping, then check that all five tasks land in the intended sections. Create the sections and move the tasks if the importer does not place them as expected.
2. Use Board view. Order the sections: New requests → Needs information → Pending decision → Approved → Not approved. Assign only demo collaborators, or leave unassigned and use the owner roles in the task descriptions.
3. For a time-based walkthrough, choose a demo date. Set REQ-103's decision due date before that date and leave it pending. The CSV deliberately leaves account assignments and calendar dates out.

## Intake form specification

| Field | Type | Intake requirement |
| --- | --- | --- |
| Role title and team | Short text | Required |
| Hiring manager or requester | Short text | Required; use a fictional role in the demo |
| Request type | Single select | New headcount or backfill |
| Business justification | Long text | Required |
| Target start date | Date | Required |
| Funding status | Single select | Confirmed or pending; pending cannot advance in this demo |
| Notes and supporting context | Long text | Optional; use fictional sample details only |

Route new submissions to **New requests**. Use the same request when corrections arrive; do not ask a manager to submit a duplicate. Where Forms or Rules are unavailable, capture the same fields in a task description and move cards manually.

## Decision controls

| Event | Owner and action |
| --- | --- |
| Complete intake and confirmed funding | Ops assigns one approver and records a decision due date. |
| Missing details or funding pending | Ops returns the same request with the missing item and a follow-up date. |
| Deadline passes without a decision | Ops follows up or escalates to a designated backup; the request stays pending. Any reassignment is recorded. |
| Approved | Record who approved and when; then hand off to Recruiting. |
| Not approved | Record who decided, when, and why; notify requester and close without a Recruiting handoff. |

Track owner, decision due date, decision date, and rationale in task fields or the task description. Configure reminders only in a demo workspace and verify them before calling them active. No rules or forms are created by importing the CSV.

## Walkthrough checks

- **REQ-102:** Missing funding does not reach the approver. Update the original task with proof of funding and recheck it before routing.
- **REQ-103:** Passing the deadline triggers follow-up, never automatic approval.
- **REQ-104:** Recruiting receives a request only after the decision is logged.
- **REQ-105:** A declined request closes with a reason and never starts recruiting.

[Back to the case study](README.md)

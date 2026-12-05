# Job Requisition Intake & Approvals

**Chavonne Jeter | Business process design | FigJam and Asana**

A hiring request should not reach Recruiting until the right person has made and recorded a decision. This sample shows how I’d screen requests for completeness, make the next owner visible, and handle delayed or declined decisions.

My project work at FlexCare included job requisition approvals in Asana. This independent, AI-assisted demonstration is inspired by that experience. The role names, scenarios, routing decisions, and records below are fictional. It does not reproduce FlexCare’s approval policy or report employer results.

![Illustrative board preview with five fictional requests showing their status, owner, and next action](board-preview.svg)

## How a request moves

```mermaid
flowchart TD
 intake(["Manager submits requisition"]) --> triage["Ops checks intake"]
 triage --> ready{"Ready for review?"}
 ready -->|"Missing information"| revise["Manager supplies details"]
 revise -.->|"Resubmits same request"| triage
 ready -->|"Complete"| queue["Ops assigns approver"]
 queue --> decision{"Decision or deadline?"}
 decision -->|"Approved"| approved["Record approval"]
 approved --> recruiting["Recruiting opens search"]
 decision -->|"Not approved"| closed["Record reason and close"]
 decision -->|"Deadline missed"| overdue["Ops escalates pending decision"]
 overdue -.->|"Decision still required"| decision
 style ready fill:#C2E5FF,stroke:#3DADFF
 style decision fill:#C2E5FF,stroke:#3DADFF
 style revise fill:#FFECBD,stroke:#FFC943
 style overdue fill:#FFECBD,stroke:#FFC943
 style approved fill:#CDF4D3,stroke:#66D575
 style closed fill:#D9D9D9,stroke:#B3B3B3
```

## Three decisions that matter

1. **Is it ready for review?** Check the request type, role, justification, target start date, and funding confirmation. If anything is missing, return the same request with a specific next action.
2. **Who owns the decision, and by when?** Operations assigns one accountable approver and records a decision due date. If the deadline passes, Operations follows up or escalates; the request remains pending.
3. **Can Recruiting begin?** Only a recorded approval unlocks the Recruiting handoff. If the request is declined, record the reason, notify the requester, and close it.

## How the tools work together

- **Google Docs-style:** [One-page decision brief](decision-brief.md) for the approver, with a recommendation, options, a deadline, and the outcome.
- **Slack-style:** [Three handoff messages and the decision log](slack-handoffs.md), from the missing-information follow-up to the Recruiting handoff.
- **Excel:** [Executive KPI Reporting Kit](../kpi-reporting/Executive_KPI_Reporting_Kit.xlsx), a separate workbook showing how I prepare verified figures for a leadership review. It is not the system of record for this request.

**Try the sample:** [Download the Asana import CSV](asana-import.csv) or [review the setup kit](asana-setup.md) for the intake form, roles, and walkthrough checks. A private Asana demo was built with the five sample requests. The public preview above is an illustration of that workflow, not a screenshot or a link to the private project.

[Back to the portfolio](../README.md)

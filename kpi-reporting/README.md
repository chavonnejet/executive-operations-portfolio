# Executive KPI Reporting Kit

**Scenario:** Three fictional departments submit October and November 2026 service measures for a monthly operating review. Some November results arrive without enough evidence to report. Leadership needs a verified scorecard, a short brief, and clear follow-up for unresolved items.

- [Executive brief](executive-brief.md): one-page readout of the fictional November review.
- [Download the Excel workbook](Executive_KPI_Reporting_Kit.xlsx): editable tracker, verification controls, and a formula-driven scorecard. The reporting periods are fixed for this demo.

![Executive summary showing confirmed performance and withheld figures](executive-summary.png)

## Reporting process

1. Give every measure a named role owner, a target, and a stable definition. Enter rate values as percentages; all six targets in this demo are minimum thresholds.
2. Enter the current result in **KPI Tracker**. Leave missing results blank. Mark received figures **Tentative** if the owner has not signed off, **Unverified** if the supporting evidence is unclear, or **Confirmed** once checked. Select **Missing** for an absent submission.
3. Check **Executive Summary**. It shows unconfirmed November values as blank, never zero. Held measures do not count as meeting or missing target. A valid confirmed 0% stays visible.
4. Read the direction and the target gap separately. An improving result can still miss the target. Percentages are compared in percentage points: 78% minus 72% is **+6 pp**, while 78% minus the 80% target is **−2 pp**.
5. Carry each unresolved item into the review with an owner and next action. Update the executive brief after rerunning the scorecard; the brief is a dated snapshot, not a live view.

## Metric definitions

| Measure | Rate definition |
| --- | --- |
| Calls answered | Answered inbound calls divided by eligible inbound calls. |
| Same-day follow-up | Eligible inquiries with a same-day response divided by inquiries due for same-day follow-up. |
| On-time handoffs | Handoffs completed by the agreed deadline divided by handoffs due. |
| Checklist completion | Records with a completed checklist divided by records requiring one. |
| Tickets resolved within SLA | Tickets resolved by their service-level deadline divided by tickets with a deadline in the period. |
| Access requests within SLA | Access requests completed by their service-level deadline divided by access requests with a deadline in the period. |

The workbook starts with precomputed fictional rates, not transaction records. For a real review, retain the source, numerator, denominator, and reporting period before marking a value Confirmed. Do not average the six rates into a single score: they measure different populations.

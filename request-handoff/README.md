# Request Handoff Automation

**Portfolio demonstration · Fictional operations request**

## The problem

A coordinator was expected to send a completed response, but preparation and sending were tracked separately. A status change alone did not establish that the approved material was available or who should act next. This example turns that handoff into a defined, testable workflow.

```mermaid
flowchart TD
    A[New request] --> B[Prepare response]
    B --> C{Approved material and owner?}
    C -- Yes --> D[Ready to send]
    C -- No --> E[Flag missing prerequisite]
    E --> B
    D --> F[Record delivery]
    F --> G[Complete request]
```

## Rule specification

| Event | Check | Action |
| --- | --- | --- |
| Preparation marked complete | Confirm preparer sign-off, approved material link, and a named sender. | If any item is missing, leave the request in preparation and notify the preparer with the specific gap. |
| All prerequisites satisfied | Check whether this request has already been handed off. | Move to **Ready to send**, notify the sender once, and retain a handoff timestamp. |
| Sender marks delivery complete | Check that a delivery reference or date is recorded. | Move to **Completed**. If evidence is absent, retain **Ready to send** and ask the sender to add it. |
| Preparation reopens before delivery | Verify whether the old approved version is still valid. | Move back to preparation, notify the sender to pause, and clear the prior handoff marker only when a revised version is ready. |

## Acceptance tests

| Test | Given | Expected outcome |
| --- | --- | --- |
| H01 | Approved material and sender are present when preparation completes. | One status transition and one sender notification. |
| H02 | Preparation is marked complete but the approved material link is absent. | Request remains in preparation; the sender is not notified to act. |
| H03 | The same completion event is processed twice. | No duplicate sender notification or timestamp overwrite. |
| H04 | The sender marks complete without a delivery reference or date. | Request stays **Ready to send** until evidence is recorded. |
| H05 | The preparer reopens the request before sending. | Send pauses; a replacement approval is required before a new handoff. |

This is an implementation-neutral specification and test plan, not a live deployment. It uses no employer data, integrations, or screenshots. [Back to portfolio](../README.md).

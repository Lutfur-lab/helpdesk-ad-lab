# Ticket 019: Create, work and resolve an incident in ServiceNow

| Field | Detail |
|---|---|
| Date | 2026-12-02 |
| Category | ServiceNow |
| Priority | Low |
| Affected user | David Miller (sample caller) |
| Status | Resolved |

## Issue
A user reports they cannot log in to their laptop. Practice of the full incident lifecycle in a ServiceNow developer instance.

## Steps taken
1. Opened the Incident list (All > Incident > All) and read the sample tickets: priority, state, category and assignment group.
2. Clicked New and filled in Caller, Category (Software), Impact 3 and Urgency 3. ServiceNow calculated Priority 4 - Low by itself.
3. Wrote a short description and a full description, set the Channel and the Assignment group (Service Desk), then clicked Submit. The ticket got the number INC0010002 and state New.
4. Added a Work note (internal): identity verified, password reset.
5. Added an Additional comment (visible to the caller) telling the user the password was reset.
6. Set the state to In Progress. The activity stream logged every change with a time.
7. Chose the resolution code Resolved - Permanent Fix Applied, wrote the resolution notes and clicked Resolve. State changed to Resolved.

## Resolution
Incident INC0010002 resolved. Key points: priority = impact + urgency, work notes are internal while additional comments go to the caller, and every ticket needs a resolution code and notes.

## Evidence
<img src="019-snow-incident-form.png" width="650" alt="New incident form: caller, category, impact, urgency and calculated priority">

*New incident form: caller, category, impact, urgency and calculated priority*

<img src="019-snow-incident-in-list.png" width="650" alt="INC0010002 in the list, state New, assigned to Service Desk">

*INC0010002 in the list, state New, assigned to Service Desk*

<img src="019-snow-activity-notes.png" width="650" alt="Activity stream: work note (yellow), customer comment, state change to In Progress">

*Activity stream: work note (yellow), customer comment, state change to In Progress*

<img src="019-snow-resolution-code.png" width="650" alt="Resolution code options and why Permanent Fix Applied was chosen">

*Resolution code options and why Permanent Fix Applied was chosen*

<img src="019-snow-incident-resolved.png" width="650" alt="INC0010002 with state Resolved">

*INC0010002 with state Resolved*

[Back to all tickets](../../README.md#tickets)

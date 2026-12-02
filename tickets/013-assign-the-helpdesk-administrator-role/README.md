# Ticket 013: Assign the Helpdesk Administrator role

| Field | Detail |
|---|---|
| Date | 2026-12-02 |
| Category | Microsoft Entra ID |
| Priority | Medium |
| Affected user | Ekhtidar Aziz |
| Status | Resolved |

## Issue
A service desk agent needs just enough rights to reset passwords, not full admin.

## Steps taken
1. Entra ID > Roles and administrators > Helpdesk Administrator.
2. Add assignments > selected the user > Add.
3. Refreshed the Assignments page: the user is listed.
4. Read the role description: it can reset passwords for non-administrators.

## Resolution
Agent has the Helpdesk Administrator role only. See ticket 015 for what this role cannot do.

## Evidence
<img src="013-entra-helpdesk-role-assigned.png" width="650" alt="Helpdesk Administrator assignment (email covered)">

*Helpdesk Administrator assignment (email covered)*

<img src="013-entra-helpdesk-role-description.png" width="650" alt="Role description and assignment count">

*Role description and assignment count*

[Back to all tickets](../../README.md#tickets)

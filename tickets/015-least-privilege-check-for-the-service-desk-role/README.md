# Ticket 015: Least-privilege check for the service desk role

| Field | Detail |
|---|---|
| Date | 2026-12-02 |
| Category | Microsoft Entra ID |
| Priority | Medium |
| Affected user | Emma Brown |
| Status | Resolved |

## Issue
Check that a service desk agent cannot do admin-only actions.

## Steps taken
1. Signed in as the Helpdesk Administrator.
2. Opened a user: Reset password is available, Delete is greyed out.
3. Opened the user's Settings tab: Account enabled is greyed out, so the agent cannot disable accounts.
4. Opened the user's Sign-in logs: 'You don't have access' (error 401), so this role cannot read sign-in logs.
5. Opened Monitoring and health > Sign-in logs in the Entra admin centre: 'Insufficient privileges' (error 403).

## Resolution
The agent can reset passwords but cannot delete or disable users or read sign-in logs. Those tasks go to a higher role.

## Evidence
<img src="015-entra-delete-greyed-out.png" width="650" alt="Reset password available, Delete greyed out">

*Reset password available, Delete greyed out*

<img src="015-entra-account-enabled-greyed.png" width="650" alt="Account enabled is read-only for the agent">

*Account enabled is read-only for the agent*

<img src="015-entra-signin-logs-no-access.png" width="650" alt="Sign-in logs are not available to the Helpdesk Administrator role">

*Sign-in logs are not available to the Helpdesk Administrator role*

<img src="015-entra-monitoring-no-access.png" width="650" alt="Monitoring and health: insufficient privileges (email covered)">

*Monitoring and health: insufficient privileges (email covered)*

[Back to all tickets](../../README.md#tickets)

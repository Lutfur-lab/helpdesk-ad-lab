# Ticket 018: Check sign-in logs

| Field | Detail |
|---|---|
| Date | 2026-12-02 |
| Category | Microsoft Entra ID |
| Priority | Medium |
| Affected user | Emma Brown |
| Status | Resolved |

## Issue
Needed to see why a user could not sign in.

## Steps taken
1. Signed in as Global Administrator (the service desk role cannot open this page, see ticket 015).
2. Entra ID > Monitoring and health > Sign-in logs.
3. Set the date range to Last 7 days and opened the User sign-ins (interactive) tab.
4. Read the columns: date, request ID, user, application, status, IP address, resource.
5. Only the administrator's own successful sign-ins were listed so far. The blocked attempt for the disabled user had not appeared yet: logs can lag behind real events.

## Resolution
Know where to find sign-in failures. To finish this ticket, re-check for the failed sign-in and read its failure reason.

## Evidence
<img src="018-entra-signin-logs.png" width="650" alt="Tenant sign-in logs for the last 7 days (user and IP columns covered)">

*Tenant sign-in logs for the last 7 days (user and IP columns covered)*

[Back to all tickets](../../README.md#tickets)

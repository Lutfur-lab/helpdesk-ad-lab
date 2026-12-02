# Ticket 018: Check sign-in logs

| Field | Detail |
|---|---|
| Date | 2026-12-02 |
| Category | Microsoft Entra ID |
| Priority | Medium |
| Affected user | Emma Brown |
| Status | Resolved |

## Issue
Needed to see why a user could not sign in and to confirm the disabled account was blocked.

## Steps taken
1. Signed in as Global Administrator (the service desk role cannot open this page, see ticket 015).
2. Entra ID > Users > Emma Brown > Sign-in logs (Last 7 days, interactive tab).
3. Read the Status and Sign-in error code columns for each attempt.
4. 12:08 Interrupted, code 50055: password had expired / must be changed after the admin reset (ticket 014).
5. 12:16 Failure, code 50057: account disabled. This is the leaver block from ticket 017.
6. 12:49 Failure, code 50126: wrong username or password entered.
7. Successful sign-ins show code 0. IP address and location columns covered for privacy.

## Resolution
Sign-in logs explain each failure with an error code: 50126 wrong password, 50057 disabled account, 50055 password expired. Only Global Administrator could read them, not the Helpdesk role.

## Evidence
<img src="018-entra-signin-logs.png" width="650" alt="Emma Brown sign-in logs showing Failure 50126, Failure 50057, Interrupted 50055 (IP, location and email covered)">

*Emma Brown sign-in logs showing Failure 50126, Failure 50057, Interrupted 50055 (IP, location and email covered)*

[Back to all tickets](../../README.md#tickets)

# Ticket 017: Disable a leaver in Entra ID

| Field | Detail |
|---|---|
| Date | 2026-12-02 |
| Category | Microsoft Entra ID |
| Priority | Medium |
| Affected user | Emma Brown |
| Status | Resolved |

## Issue
An employee has left. Their cloud access must be blocked.

## Steps taken
1. Signed in as Global Administrator (the service desk role cannot do this, see ticket 015).
2. Users > Emma Brown > Edit properties > Settings tab.
3. Unticked Account enabled and saved.
4. Tried to sign in as the user: Microsoft blocks the sign-in. The message says the account has been locked, although the account is disabled.

## Resolution
Sign-in blocked. The account is kept, not deleted, in case it is needed later.

## Evidence
<img src="017-entra-account-disabled.png" width="650" alt="Account enabled is unticked">

*Account enabled is unticked*

<img src="017-entra-signin-blocked.png" width="650" alt="Sign-in blocked (email covered)">

*Sign-in blocked (email covered)*

[Back to all tickets](../../README.md#tickets)

# Ticket 002: Account lockout

| Field | Detail |
|---|---|
| Date | 2026-11-24 |
| Category | Active Directory |
| Priority | Medium |
| Affected user | sara.khan |
| Status | Resolved |

## Issue
User cannot sign in. Account locked after repeated wrong passwords.

## Steps taken
1. Confirmed the lockout policy: 3 invalid attempts.
2. Reproduced it on CLIENT01: Windows says the account is locked out.
3. Opened the user in ADUC > Account tab: the 'Unlock account' box is available because the account is locked.
4. Ticked 'Unlock account' > OK.
5. Asked the user to sign in again.

## Resolution
Account unlocked. User can sign in.

## Evidence
<img src="../screenshots/002-locked-out-message.png" width="650" alt="Sign-in message on CLIENT01 for a locked account">

*Sign-in message on CLIENT01 for a locked account*

<img src="../screenshots/002-unlock-account.png" width="650" alt="Unlock account option on the Account tab">

*Unlock account option on the Account tab*

[Back to all tickets](../README.md#tickets)

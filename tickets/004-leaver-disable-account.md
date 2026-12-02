# Ticket 004: Leaver: disable account

| Field | Detail |
|---|---|
| Date | 2026-12-02 |
| Category | Active Directory |
| Priority | Medium |
| Affected user | sara.khan |
| Status | Resolved |

## Issue
Employee has left the company. Access must be removed but the account kept.

## Steps taken
1. Right-clicked the account in ADUC > Disable Account. ADUC confirmed the object was disabled.
2. Removed the user from security groups on the Member Of tab (ADUC asks for confirmation).
3. Tested sign-in on CLIENT01: Windows shows 'Your account has been disabled.'
4. Added a leaver note in the Description field.
5. Created a Disabled Users OU and moved the account into it.

## Resolution
Account disabled, groups removed, annotated and moved to Disabled Users. It was not deleted, so it can be restored if needed.

## Evidence
<img src="../screenshots/004-disable-confirmation.png" width="650" alt="ADUC confirms the account is disabled (shown for john smith)">

*ADUC confirms the account is disabled (shown for john smith)*

<img src="../screenshots/004-remove-groups.png" width="650" alt="Removing the user from a group">

*Removing the user from a group*

<img src="../screenshots/004-signin-blocked.png" width="650" alt="Sign-in blocked on CLIENT01 for sara khan">

*Sign-in blocked on CLIENT01 for sara khan*

<img src="../screenshots/004-disabled-users-ou.png" width="650" alt="Account in the Disabled Users OU with a leaver note">

*Account in the Disabled Users OU with a leaver note*

[Back to all tickets](../README.md#tickets)

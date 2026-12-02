# Ticket 009: Find locked-out users

| Field | Detail |
|---|---|
| Date | 2026-12-02 |
| Category | Active Directory |
| Priority | Medium |
| Affected user | sara.khan |
| Status | Resolved |

## Issue
Users report they cannot log in. Needed to find locked accounts.

## Steps taken
1. Locked the account by entering 3 wrong passwords on CLIENT01.
2. Ran Search-ADAccount -LockedOut | Select Name in PowerShell: the account was listed.
3. Created a saved query in ADUC for locked users.
4. Unlocked the account on the Account tab.

## Resolution
Locked account found and unlocked. The GUI saved query returned no results while PowerShell showed the account, so PowerShell is the reliable method (see lessons learned).

## Evidence
<img src="../screenshots/009-saved-query-settings.png" width="650" alt="Saved query settings in ADUC">

*Saved query settings in ADUC*

<img src="../screenshots/009-saved-query-empty.png" width="650" alt="Saved query result">

*Saved query result*

[Back to all tickets](../README.md#tickets)

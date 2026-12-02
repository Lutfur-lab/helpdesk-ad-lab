# Ticket 008: Move user to another OU

| Field | Detail |
|---|---|
| Date | 2026-12-02 |
| Category | Active Directory |
| Priority | Low |
| Affected user | safwan.ali |
| Status | Resolved |

## Issue
Employee changed department from Sales to IT.

## Steps taken
1. Checked the current OU: Get-ADUser safwan.ali | Select DistinguishedName gave OU=Sales.
2. Moved the account to the IT OU in ADUC.
3. Ran the same command again: OU=IT.

## Resolution
Account is in the IT OU. Group membership should be updated to match the new department (see KB-005).

## Evidence
<img src="../screenshots/008-ou-before-after.png" width="650" alt="DistinguishedName before (Sales) and after (IT)">

*DistinguishedName before (Sales) and after (IT)*

[Back to all tickets](../README.md#tickets)

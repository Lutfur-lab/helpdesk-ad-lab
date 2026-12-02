# Ticket 007: Check a user's groups

| Field | Detail |
|---|---|
| Date | 2026-12-02 |
| Category | Active Directory |
| Priority | Low |
| Affected user | john.smith |
| Status | Resolved |

## Issue
User cannot access a resource. Needed to check group membership.

## Steps taken
1. Ran Get-ADPrincipalGroupMembership john.smith | Select Name in PowerShell.
2. Result: Domain Users and Sales-staff only.
3. Compared this to what the resource requires: IT-Support was missing.

## Resolution
Found the missing group. The fix is in ticket 006. See lessons learned for a typo I hit first.

## Evidence
<img src="../screenshots/007-groups-powershell.png" width="650" alt="PowerShell shows john.smith's groups">

*PowerShell shows john.smith's groups*

[Back to all tickets](../README.md#tickets)

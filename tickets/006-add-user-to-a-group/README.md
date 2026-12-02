# Ticket 006: Add user to a group

| Field | Detail |
|---|---|
| Date | 2026-12-02 |
| Category | Active Directory |
| Priority | Low |
| Affected user | john.smith |
| Status | Resolved |

## Issue
User needs access to the IT-Support group.

## Steps taken
1. Opened the user > Member Of tab > Add.
2. Added IT-Support and applied.
3. Checked with Get-ADPrincipalGroupMembership.

## Resolution
User is a member of IT-Support. The user must sign out and in again.

## Evidence
_Screenshots to be added._

[Back to all tickets](../../README.md#tickets)

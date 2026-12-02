# Ticket 001: Password reset

| Field | Detail |
|---|---|
| Date | 2026-12-02 |
| Category | Active Directory |
| Priority | Low |
| Affected user | sara.khan |
| Status | Resolved |

## Issue
User forgot their password and cannot sign in.

## Steps taken
1. Verified the user's identity.
2. Opened Active Directory Users and Computers on DC01.
3. Right-clicked the user > Reset Password.
4. Set a temporary password and ticked 'User must change password at next logon'.
5. On CLIENT01 the user signed in with the temporary password: Windows asked for a new one.
6. The user entered a new password and Windows confirmed the change.

## Resolution
Password reset. The user signed in and set their own new password.

## Evidence
<img src="001-must-change-prompt.png" width="650" alt="Windows asks the user to change the temporary password">

*Windows asks the user to change the temporary password*

<img src="001-change-password-form.png" width="650" alt="User enters the new password">

*User enters the new password*

<img src="001-password-changed.png" width="650" alt="Password changed successfully">

*Password changed successfully*

[Back to all tickets](../../README.md#tickets)

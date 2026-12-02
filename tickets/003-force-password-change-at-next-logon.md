# Ticket 003: Force password change at next logon

| Field | Detail |
|---|---|
| Date | 2026-12-02 |
| Category | Active Directory |
| Priority | Low |
| Affected user | sara.khan |
| Status | Resolved |

## Issue
A user must set their own password at next sign-in.

## Steps taken
1. Opened the user > Account tab.
2. Ticked 'User must change password at next logon' (untick 'Password never expires' first).
3. Signed in on CLIENT01: Windows says the password must be changed before signing in.
4. Entered the old password, then the new password twice.
5. The first new password was rejected because it did not meet the domain complexity rules.
6. Chose a compliant password: Windows confirmed the change.

## Resolution
The user set their own password at first sign-in. See lessons learned for the complexity rules.

## Evidence
<img src="../screenshots/003-must-change-prompt.png" width="650" alt="Windows asks the user to change the password">

*Windows asks the user to change the password*

<img src="../screenshots/003-change-password-form.png" width="650" alt="Change password form">

*Change password form*

<img src="../screenshots/003-password-rejected.png" width="650" alt="A weak password is rejected by the domain policy">

*A weak password is rejected by the domain policy*

<img src="../screenshots/003-password-changed.png" width="650" alt="Password changed successfully">

*Password changed successfully*

[Back to all tickets](../README.md#tickets)

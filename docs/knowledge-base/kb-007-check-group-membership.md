# KB-007: Check a user's groups

**When to use:** Use when you need to know what a user can access.

## Steps
1. GUI: open the user > **Member Of** tab.
2. PowerShell: `Get-ADPrincipalGroupMembership username | Select Name`.
3. On the user's PC: `whoami /groups` shows the groups in the current sign-in.

## Notes
A group added recently only shows in `whoami /groups` after the user signs in again.

[Back to README](../../README.md)

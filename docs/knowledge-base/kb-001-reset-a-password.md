# KB-001: Reset a user's password

**When to use:** Use when a user forgot their password.

## Steps
1. Verify the user's identity first (company process: ID check or call back on a known number).
2. Open **Active Directory Users and Computers**.
3. Find the user, right-click > **Reset Password**.
4. Enter a temporary password. Tick **User must change password at next logon**. Tick **Unlock the user's account** if needed.
5. Give the temporary password to the user securely, never by email.
6. Ask the user to sign in and set a new password.

## Notes
The new password must meet the domain rules (length, upper and lower case, number, symbol). If Windows rejects it, ask for a longer one.

[Back to README](../../README.md)

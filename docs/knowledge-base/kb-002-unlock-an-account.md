# KB-002: Unlock a locked account

**When to use:** Use when a user says their password is correct but they cannot sign in.

## Steps
1. Open **Active Directory Users and Computers** and double-click the user.
2. Go to the **Account** tab.
3. Tick **Unlock account** > **OK**.
4. Ask the user to try again.
5. Ask why it locked (old password saved on a phone or mapped drive is common).

## Notes
PowerShell: `Search-ADAccount -LockedOut` lists locked accounts. `Unlock-ADAccount -Identity username` unlocks one.

[Back to README](../../README.md)

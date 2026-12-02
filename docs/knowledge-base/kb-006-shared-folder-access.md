# KB-006: Give access to a shared folder

**When to use:** Use when a user cannot open a shared folder.

## Steps
1. Find which group controls the folder (check the folder's **Security** tab).
2. Get approval from the folder owner.
3. Add the user to that group, not directly to the folder.
4. Ask the user to sign out and in again.
5. Test by opening the share path, for example `\\DC01\HR`.

## Notes
Effective access is the stricter of the share permission and the NTFS permission. Give Change or Modify, not Full Control.

[Back to README](../../README.md)

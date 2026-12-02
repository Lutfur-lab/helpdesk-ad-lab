# KB-005: Change of department (mover)

**When to use:** Use when an employee moves to another team.

## Steps
1. Move the account to the new department's OU.
2. Remove the old department groups.
3. Add the new department groups.
4. Update the Description or job title.
5. Ask the user to sign out and in again.
6. Record the ticket.

## Notes
Check with: `Get-ADUser username | Select DistinguishedName` and `Get-ADPrincipalGroupMembership username | Select Name`.

[Back to README](../../README.md)

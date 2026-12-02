# KB-009: Which Entra role does the service desk need?

**When to use:** Use when deciding what rights an agent should have.

## Steps
1. Give agents the lowest role that does the job.
2. **Helpdesk Administrator:** reset passwords for non-admin users.
3. **Authentication Administrator:** reset MFA methods for non-admin users.
4. **User Administrator:** create and manage users and groups.
5. Keep **Global Administrator** for a very small number of people.

## Notes
Test what a role cannot do. For example, Helpdesk Administrator cannot delete or disable users.

[Back to README](../../README.md)

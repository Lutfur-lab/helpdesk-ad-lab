# Help Desk Lab: Active Directory, Microsoft Entra ID and ServiceNow

A home lab where I practise everyday IT service desk work in Active Directory. Each task is written up the way a support team would: a ticket with the issue, steps taken, the fix and screenshot evidence, plus the checklists and knowledge-base articles I would use at work.

![Lab diagram](docs/lab-diagram.svg)

## Lab
- **DC01:** Windows Server 2025, domain controller for `lab.local`
- **CLIENT01:** Windows 11, domain-joined workstation
- **Platform:** VirtualBox, internal network `labnet`
- **Cloud:** a free Microsoft Entra ID tenant, with a service desk agent on the Helpdesk Administrator role
- Full details: [docs/lab-setup.md](docs/lab-setup.md)

## Tickets

### Active Directory (on-premises)
| # | Ticket | Priority | Status |
|---|---|---|---|
| 001 | [Password reset](tickets/001-password-reset/) | Low | Complete |
| 002 | [Account lockout](tickets/002-account-lockout/) | Medium | Complete |
| 003 | [Force password change at next logon](tickets/003-force-password-change-at-next-logon/) | Low | Complete |
| 004 | [Leaver: disable account](tickets/004-leaver-disable-account/) | Medium | Complete |
| 005 | [New starter account](tickets/005-new-starter-account/) | Medium | Complete |
| 006 | [Add user to a group](tickets/006-add-user-to-a-group/) | Low | Draft |
| 007 | [Check a user's groups](tickets/007-check-user-groups/) | Low | Complete |
| 008 | [Move user to another OU](tickets/008-move-user-to-another-ou/) | Low | Complete |
| 009 | [Find locked-out users](tickets/009-find-locked-out-users/) | Medium | Complete |
| 010 | [Shared folder access (HR)](tickets/010-shared-folder-access-hr/) | Medium | Complete |
| 011 | [Join a PC to the domain](tickets/011-join-a-pc-to-the-domain/) | Medium | Complete |

### Microsoft Entra ID (cloud)
| # | Ticket | Priority | Status |
|---|---|---|---|
| 012 | [Create a user in Entra ID](tickets/012-create-a-user-in-entra-id/) | Low | Complete |
| 013 | [Assign the Helpdesk Administrator role](tickets/013-assign-the-helpdesk-administrator-role/) | Medium | Complete |
| 014 | [Reset a password in Entra ID](tickets/014-reset-a-password-in-entra-id/) | Low | Complete |
| 015 | [Least-privilege check for the service desk role](tickets/015-least-privilege-check-for-the-service-desk-role/) | Medium | Complete |
| 016 | [Add a user to a group in Entra ID](tickets/016-add-a-user-to-a-group-in-entra-id/) | Low | Complete |
| 017 | [Disable a leaver in Entra ID](tickets/017-disable-a-leaver-in-entra-id/) | Medium | Complete |
| 018 | [Check sign-in logs](tickets/018-check-sign-in-logs/) | Medium | Complete |

### ServiceNow (ITSM tool)
| # | Ticket | Priority | Status |
|---|---|---|---|
| 019 | [Create, work and resolve an incident in ServiceNow](tickets/019-create-work-and-resolve-an-incident-in-servicenow/) | Low | Complete |

"Draft" tickets are written up and waiting for screenshots.

## Knowledge base
- [KB-001: Reset a user's password](docs/knowledge-base/kb-001-reset-a-password.md)
- [KB-002: Unlock a locked account](docs/knowledge-base/kb-002-unlock-an-account.md)
- [KB-003: New starter checklist](docs/knowledge-base/kb-003-new-starter-checklist.md)
- [KB-004: Leaver checklist](docs/knowledge-base/kb-004-leaver-checklist.md)
- [KB-005: Change of department (mover)](docs/knowledge-base/kb-005-mover-checklist.md)
- [KB-006: Give access to a shared folder](docs/knowledge-base/kb-006-shared-folder-access.md)
- [KB-007: Check a user's groups](docs/knowledge-base/kb-007-check-group-membership.md)
- [KB-008: Reset a password in Entra ID](docs/knowledge-base/kb-008-reset-a-password-in-entra-id.md)
- [KB-009: Which Entra role does the service desk need?](docs/knowledge-base/kb-009-service-desk-roles.md)
- [KB-010: Work notes vs additional comments (ServiceNow)](docs/knowledge-base/kb-010-work-notes-vs-comments.md)

## Process and reference
- [How I handle a ticket](docs/ticket-process.md)
- [PowerShell cheat sheet](docs/powershell-cheatsheet.md)
- [Issues faced and lessons learned](docs/lessons-learned.md)
- [Blank ticket template](tickets/TEMPLATE.md)

## Skills shown
- Joiner, mover, leaver: new starters, department moves, leaver clean-up
- Passwords and lockouts: reset, forced change, find and unlock locked accounts
- OU and group management, and checking group membership
- Shared folder access: share and NTFS permissions, tested with member and non-member accounts
- ServiceNow: create, work and resolve an incident (priority, work notes vs comments, resolution code)
- Cloud identity: create users, reset passwords, groups, disable leavers in Microsoft Entra ID
- Least privilege: a service desk agent on the Helpdesk Administrator role, with limits tested
- PowerShell checks alongside the GUI
- Clear ticket notes, troubleshooting and documentation

## Next steps
- Group Policy: drive mapping and password policy
- Break/fix drills
- Microsoft 365: licences, shared mailbox, Teams

## Author
MD Lutfur Rahaman

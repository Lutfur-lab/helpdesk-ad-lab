# Help Desk Active Directory Lab

A home lab where I practise everyday IT service desk work in Active Directory. Each task is written up the way a support team would: a ticket with the issue, steps taken, the fix and screenshot evidence, plus the checklists and knowledge-base articles I would use at work.

![Lab diagram](docs/lab-diagram.svg)

## Lab
- **DC01:** Windows Server 2025, domain controller for `lab.local`
- **CLIENT01:** Windows 11, domain-joined workstation
- **Platform:** VirtualBox, internal network `labnet`
- Full details: [docs/lab-setup.md](docs/lab-setup.md)

## Tickets
| # | Ticket | Priority | Status |
|---|---|---|---|
| 001 | [Password reset](tickets/001-password-reset.md) | Low | Draft |
| 002 | [Account lockout](tickets/002-account-lockout.md) | Medium | Complete |
| 003 | [Force password change at next logon](tickets/003-force-password-change-at-next-logon.md) | Low | Complete |
| 004 | [Leaver: disable account](tickets/004-leaver-disable-account.md) | Medium | Complete |
| 005 | [New starter account](tickets/005-new-starter-account.md) | Medium | Complete |
| 006 | [Add user to a group](tickets/006-add-user-to-a-group.md) | Low | Draft |
| 007 | [Check a user's groups](tickets/007-check-user-groups.md) | Low | Complete |
| 008 | [Move user to another OU](tickets/008-move-user-to-another-ou.md) | Low | Complete |
| 009 | [Find locked-out users](tickets/009-find-locked-out-users.md) | Medium | Complete |
| 010 | [Shared folder access (HR)](tickets/010-shared-folder-access-hr.md) | Medium | Complete |
| 011 | [Join a PC to the domain](tickets/011-join-a-pc-to-the-domain.md) | Medium | Complete |

"Draft" tickets are written up and waiting for screenshots.

## Knowledge base
- [KB-001: Reset a user's password](docs/knowledge-base/kb-001-reset-a-password.md)
- [KB-002: Unlock a locked account](docs/knowledge-base/kb-002-unlock-an-account.md)
- [KB-003: New starter checklist](docs/knowledge-base/kb-003-new-starter-checklist.md)
- [KB-004: Leaver checklist](docs/knowledge-base/kb-004-leaver-checklist.md)
- [KB-005: Change of department (mover)](docs/knowledge-base/kb-005-mover-checklist.md)
- [KB-006: Give access to a shared folder](docs/knowledge-base/kb-006-shared-folder-access.md)
- [KB-007: Check a user's groups](docs/knowledge-base/kb-007-check-group-membership.md)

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
- PowerShell checks alongside the GUI
- Clear ticket notes, troubleshooting and documentation

## Next steps
- Group Policy: drive mapping and password policy
- Break/fix drills
- Microsoft 365 and Entra ID labs

## Author
MD Lutfur Rahaman

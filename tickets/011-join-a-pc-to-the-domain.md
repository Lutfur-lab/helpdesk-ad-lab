# Ticket 011: Join a PC to the domain

| Field | Detail |
|---|---|
| Date | 2026-12-02 |
| Category | Active Directory |
| Priority | Medium |
| Affected user | CLIENT01 |
| Status | Resolved |

## Issue
A new Windows 11 PC needs to join lab.local.

## Steps taken
1. Set the client DNS to the domain controller (192.168.10.10).
2. Settings > System > About > Domain or workgroup > Change > lab.local.
3. Entered admin credentials and restarted.
4. Signed in with a domain account and ran whoami: the result starts with lab\\.
5. Tried echo %logonserver% in PowerShell: it printed the text unchanged. In PowerShell use $env:LOGONSERVER, or run it in Command Prompt.

## Resolution
CLIENT01 is domain-joined and accepts domain sign-ins.

## Evidence
<img src="../screenshots/011-whoami-domain-user.png" width="650" alt="whoami shows a domain account on CLIENT01">

*whoami shows a domain account on CLIENT01*

[Back to all tickets](../README.md#tickets)

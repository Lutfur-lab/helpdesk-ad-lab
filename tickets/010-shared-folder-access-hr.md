# Ticket 010: Shared folder access (HR)

| Field | Detail |
|---|---|
| Date | 2026-12-02 |
| Category | Active Directory |
| Priority | Medium |
| Affected user | Md Rahaman (HR), a non-HR user |
| Status | Resolved |

## Issue
HR staff need access to the HR shared folder. Other staff must not.

## Steps taken
1. Created C:\Shares\HR and shared it as \\DC01\HR.
2. Share permissions: removed Everyone, added HR-Files with Change (first set to Read, which blocked writing).
3. NTFS permissions: disabled inheritance, removed Users, added HR-Files with Modify.
4. Added the HR user to HR-Files and left the other user out.
5. Tested on CLIENT01: the HR user created a file and folder; the non-member got Access denied.

## Resolution
Only HR-Files members can use the folder. Group changes apply after a new sign-in.

## Evidence
<img src="../screenshots/010-hr-ou-and-group.png" width="650" alt="HR OU with the HR-Files group and users">

*HR OU with the HR-Files group and users*

<img src="../screenshots/010-share-permissions.png" width="650" alt="Share permissions: HR-Files with Change">

*Share permissions: HR-Files with Change*

<img src="../screenshots/010-ntfs-permission-entry.png" width="650" alt="NTFS entry: HR-Files with Modify">

*NTFS entry: HR-Files with Modify*

<img src="../screenshots/010-ntfs-permissions-list.png" width="650" alt="NTFS permission list after disabling inheritance">

*NTFS permission list after disabling inheritance*

<img src="../screenshots/010-test-member-access.png" width="650" alt="HR member can create files in \\DC01\hr">

*HR member can create files in \\DC01\hr*

<img src="../screenshots/010-test-non-member-denied.png" width="650" alt="Non-member is denied access">

*Non-member is denied access*

[Back to all tickets](../README.md#tickets)

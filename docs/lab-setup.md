# Lab setup

## Environment
| Item | Detail |
|---|---|
| Hypervisor | VirtualBox |
| DC01 | Windows Server 2025 Standard Evaluation, 192.168.10.10 |
| CLIENT01 | Windows 11 Enterprise Evaluation, 192.168.10.20 |
| Network | Internal Network `labnet` |
| Domain | lab.local |

![Lab diagram](lab-diagram.svg)

## Directory structure
| Type | Names |
|---|---|
| OUs | Sales, IT, HR, Disabled Users |
| Groups | Sales-Staff, HR-Files, IT-Support |
| Users | sara.khan, john.smith, amy.jones, tom.lee, safwan.ali, Md Rahaman, Md Rana |

<img src="../screenshots/lab-ou-structure.png" width="600" alt="Active Directory OU structure">

<img src="../screenshots/lab-vms-running.png" width="800" alt="DC01 and CLIENT01 running in VirtualBox">

*Both VMs running. I use VirtualBox snapshots to roll back between tasks.*

## Policy
- Account lockout: 3 invalid attempts (Default Domain Policy)

## Build summary
1. Created both VMs and put them on the internal network `labnet`.
2. Gave DC01 a static IP and installed Active Directory Domain Services.
3. Promoted DC01 to a domain controller (new forest `lab.local`).
4. Created OUs, users and security groups.
5. Joined CLIENT01 to the domain and signed in with a domain account.
6. Set an account lockout policy and tested it.

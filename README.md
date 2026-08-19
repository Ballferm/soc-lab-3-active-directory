# SOC Lab Project 3: Active Directory with Windows Server

## Overview

This project simulates a small corporate Active Directory environment, built entirely in a home lab using VMware Workstation. It covers the full lifecycle of standing up a Windows domain: promoting a server to a Domain Controller, structuring the directory with Organizational Units (OUs), provisioning users and groups, enforcing security policy through Group Policy Objects (GPOs), and joining a client workstation to the domain.

This is the third project in a five-part SOC home lab portfolio focused on building foundational skills for a career in Security Operations. Previous projects covered Linux/Apache server administration and network traffic analysis with Wireshark.

## Objectives

- Stand up a Windows Server 2022 Domain Controller from scratch
- Design a logical OU structure to reflect a small organization
- Provision and manage users, groups, and computer objects
- Author and link a Group Policy Object to enforce a security control (logon banner)
- Join a Windows 11 client to the domain and verify policy enforcement end-to-end
- Document and troubleshoot real-world configuration issues as they arose

## Lab Topology

| Machine | Role | OS | IP Address | 
|---|---|---|---|
| soc-lab-dc01 | Domain Controller / DNS | Windows Server 2022 Standard (Desktop Experience) | 192.168.200.10 |
| soc-lab-client01 | Domain-joined workstation | Windows 11 Pro | 192.168.200.20 |

Both VMs run on a **Host-only** VMware virtual network, isolated from the host's internet connection, with the Domain Controller acting as its own DNS server.

**Domain:** `soclab.local` (NetBIOS: `SOCLAB`)

## Environment Specs

**Domain Controller (soc-lab-dc01)**
- 4GB RAM, 2 vCPU, 60GB disk
- Windows Server 2022 Standard Evaluation (Desktop Experience)
- Static IP: `192.168.200.10`, DNS: `127.0.0.1` (self-referencing)

**Client (soc-lab-client01)**
- 4GB RAM, 2 vCPU, 64GB disk
- Windows 11 Pro
- Static IP: `192.168.200.20`, DNS: `192.168.200.10`

## Build Process

### Phase 1: Domain Controller Setup
- Built `soc-lab-dc01` in VMware Workstation with a Host-only network adapter
- Installed Windows Server 2022 Standard (Desktop Experience)
- Configured a static IP and self-referencing DNS
- Installed the AD DS and DNS server roles
- Promoted the server to a Domain Controller, creating a new forest and domain: `soclab.local`

### Phase 2: OU Structure, Users, and Groups
- Built an OU structure: **Employees**, **IT**, **Workstations**
- Created three standard user accounts in the Employees OU (John Smith, Mike Chen, Sarah Connor), each configured to require a password change at next logon
- Created a Global Security group ("Sales") in the Employees OU containing all three users

### Phase 3: Group Policy
- Created a GPO named **"Employees- Logon Legal Notice"**
- Configured the *Interactive logon: Message text* and *Interactive logon: Message title* security settings under Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options
- Initially linked only to the Employees OU (a user-based link)

### Phase 4: Client Build and Domain Join
- Built `soc-lab-client01` with Windows 11 Pro, using the generic Microsoft setup key to bypass product key validation during install
- Completed Windows 11 OOBE offline (bypassing the internet requirement using the `oobe\bypassnro` command)
- Configured a static IP pointing DNS at the Domain Controller
- Verified network connectivity to the DC via `ping` and `nslookup`
- Renamed the machine to `CLIENT01` and joined it to `soclab.local`
- Logged in successfully as a domain account (`administrator@soclab.local`), confirming the join

### Phase 5: GPO Verification and Troubleshooting
On first login, the logon banner GPO did not appear. Investigation showed the GPO was linked only to the **Employees** OU — a Computer Configuration policy setting will only apply based on where the *computer* object resides in AD, not the user. Since `CLIENT01` had landed in the default `Computers` container (not linked to any GPO), the policy never applied.

**Resolution:**
- Moved the `CLIENT01` computer object into the **Workstations** OU
- Linked the existing "Employees- Logon Legal Notice" GPO to the Workstations OU as well
- Ran `gpupdate /force` on the client and signed out to trigger a fresh logon

The **"Authorized Access Only"** banner then displayed correctly before the credential prompt, confirming the policy was enforced end-to-end.

## Screenshots

> Screenshots are stored in the `screenshots/` folder using their original filenames.

### Phase 1: Domain Controller Setup

![DC static IP and DNS configuration](screenshots/Screenshot%20%281219%29.png)
*Configuring a static IP and self-referencing DNS on soc-lab-dc01*

![AD DS Configuration Wizard - Review Options](screenshots/Screenshot%20%281231%29.png)
*Reviewing the forest and domain settings before promoting soc-lab-dc01 to a Domain Controller*

![AD DS and DNS roles installed](screenshots/Screenshot%20%281234%29.png)
*Server Manager Dashboard confirming the AD DS and DNS roles are installed and running*

### Phase 2: OU Structure, Users, and Groups

![Active Directory Users and Computers - soclab.local domain](screenshots/Screenshot%20%281293%29.png)
*ADUC open against the newly created soclab.local domain*

![Creating a new user - John Smith](screenshots/Screenshot%20%281300%29.png)
*Provisioning the first user account (jsmith) in the Employees OU*

![Users created in Employees OU](screenshots/Screenshot%20%281304%29.png)
*John Smith, Mike Chen, and Sarah Connor created in the Employees OU, alongside the IT and Workstations OUs*

![Sales security group created](screenshots/Screenshot%20%281308%29.png)
*The Sales Global Security group added to the Employees OU*

![Adding members to the Sales group](screenshots/Screenshot%20%281309%29.png)
*Selecting John Smith, Mike Chen, and Sarah Connor to add as members of the Sales group*

![Sales group membership confirmed](screenshots/Screenshot%20%281310%29.png)
*All three users confirmed as members of the Sales security group*

### Phase 3: Group Policy Configuration

![GPO logon banner configuration](screenshots/Screenshot%20%281320%29.png)
*Configuring the Interactive logon: Message text and Message title security settings in the "Employees- Logon Legal Notice" GPO*

### Phase 4: Client Build and Domain Join

![Network verification and domain join success](screenshots/Screenshot%20%281355%29.png)
*Confirming connectivity to the DC (ping, nslookup) from soc-lab-client01, followed by a successful domain join ("Welcome to the soclab.local domain")*

### Phase 5: GPO Troubleshooting and Verification

![GPO linked to Workstations OU](screenshots/Screenshot%20%281365%29.png)
*Linking the "Employees- Logon Legal Notice" GPO to the Workstations OU after discovering it wasn't applying to the computer object*

![Authorized Access Only banner verified](screenshots/Screenshot%20%281366%29.png)
*The logon banner displaying correctly on soc-lab-client01 after moving the computer object and re-linking the GPO*

## Challenges and Troubleshooting

- **VMware Easy Install boot failure:** The DC's install triggered a "cannot find license terms" error caused by VMware auto-inserting a floppy device (`autoinst.flp`). Resolved by removing the floppy device from VM settings and booting manually via the UEFI Boot Manager.
- **Windows 11 product key validation:** Setup rejected the initial key. Resolved using Microsoft's generic Windows 11 Pro setup key (a standard, publicly documented workaround for lab/evaluation installs).
- **Offline OOBE on an isolated network:** The client VM has no internet access by design (Host-only network). Used `oobe\bypassnro` from an elevated Command Prompt during setup to skip the forced network requirement.
- **GPO not applying to the client:** The most instructive issue in this project — a Computer Configuration GPO linked to a user-containing OU (Employees) will not apply to a computer object sitting elsewhere in the directory (in this case, the default Computers container). Fixed by moving the computer object into an OU the GPO was actually linked to, reinforcing the distinction between User and Computer Configuration policy scope in AD.

## Skills Demonstrated

- Windows Server installation and Domain Controller promotion
- Active Directory Domain Services (AD DS) and DNS configuration
- Organizational Unit (OU) design and directory structuring
- User and group account provisioning
- Group Policy Object (GPO) authoring, linking, and troubleshooting
- Client domain join and static network configuration
- Diagnosing and resolving real-world AD policy scope issues

## Tools Used

- VMware Workstation Pro/Player
- Windows Server 2022 Standard (Desktop Experience)
- Windows 11 Pro
- Active Directory Users and Computers (ADUC)
- Group Policy Management Console (GPMC)

## Next Steps

This environment will serve as the foundation for **Project 4: SIEM with Wazuh**, where a Wazuh manager will be deployed on a fresh Ubuntu Server VM with agents installed across the lab, including this Domain Controller and client, to begin collecting and correlating security event logs.

---

*Part of a five-project SOC home lab portfolio. See other projects: [soc-lab-1-linux-apache](https://github.com/Ballferm/soc-lab-1-linux-apache), [soc-lab-network-traffic-analysis](https://github.com/Ballferm/soc-lab-network-traffic-analysis)*

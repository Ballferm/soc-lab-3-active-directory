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
- Moved the `CLIENT01` computer object

# MyCorp – System Administration Home Lab

A practical enterprise IT infrastructure lab built using VMware Workstation, Windows Server 2022, Windows 10, and pfSense.

This project demonstrates hands-on experience in Windows Server administration, Active Directory, DNS, DHCP, network security, firewall configuration, backup and recovery, monitoring, and IT infrastructure management.

## Project Overview

The objective of this project was to design and implement a virtualized corporate IT environment that simulates common enterprise system administration tasks.

The lab includes a Windows Server domain controller, a Windows 10 domain client, and a pfSense firewall to manage and secure network traffic.

## Technologies Used

- VMware Workstation
- Windows Server 2022
- Windows 10
- Active Directory Domain Services (AD DS)
- DNS and DHCP
- Group Policy (GPO)
- pfSense Community Edition 2.9.2
- Windows Defender Firewall
- Windows Defender Antivirus
- Windows Server Backup
- PowerShell
- TCP/IP Networking
- Git and GitHub

## Lab Architecture

| Component | Configuration | Role |
|---|---|---|
| DC01 | Windows Server 2022 | Domain Controller, DNS, DHCP |
| CLIENT01 | Windows 10 | Domain Client |
| pfSense | Community Edition 2.9.2 | Firewall and Router |

### Network Configuration

| Device | IP Address |
|---|---|
| DC01 | 192.168.10.10 |
| CLIENT01 | 192.168.10.100 |
| pfSense LAN | 192.168.10.254 |
| pfSense WAN | 192.168.152.152 |

- Domain Name: `mycorp.local`
- NetBIOS Name: `MYCORP`
- Network Subnet: `192.168.10.0/24`
- DHCP Range: `192.168.10.100 – 192.168.10.200`
- DNS Server: `192.168.10.10`

## Implemented Tasks

### 1. Virtual Infrastructure Setup
- Created Windows Server 2022 and Windows 10 virtual machines.
- Configured VMware virtual networking.
- Implemented static and dynamic IP addressing.

### 2. Active Directory Administration
- Installed and configured Active Directory Domain Services.
- Created the `mycorp.local` domain.
- Created departmental Organizational Units (OUs): IT, HR, and SALES.
- Created domain users and security groups.
- Joined CLIENT01 to the domain.

### 3. DNS and DHCP Configuration
- Installed and configured DNS and DHCP services.
- Created and configured a DHCP scope.
- Configured DNS forwarders.
- Tested domain name resolution and DHCP address allocation.

### 4. Firewall and Network Security
- Installed and configured pfSense.
- Configured WAN and LAN interfaces.
- Created firewall rules to control network traffic.
- Tested DNS traffic restrictions.
- Verified HTTPS connectivity.
- Configured Windows Defender Firewall logging.

### 5. Backup and Disaster Recovery
- Installed Windows Server Backup.
- Configured a dedicated backup disk.
- Created a test backup.
- Deleted a test file and successfully restored it.
- Verified the restored file and its contents.

### 6. Monitoring and Performance Management
- Monitored CPU, memory, disk, and network activity.
- Used Task Manager, Resource Monitor, and Performance Monitor.
- Inspected Windows Event Viewer logs.
- Monitored critical Windows Server services.
- Used PowerShell to inspect system and network information.

### 7. Advanced Active Directory Management
- Created departmental security groups.
- Configured NTFS permissions for departmental folders.
- Created SMB network shares for IT, HR, and SALES.
- Implemented department-based access restrictions.
- Configured Group Policy restrictions for Control Panel and Command Prompt.
- Tested shared-folder access using domain user accounts.

### 8. Final Documentation
- Created technical documentation for implemented tasks.
- Captured screenshots as implementation evidence.
- Prepared a final project report.

## Repository Structure

```text
MyCorp-System-Administration/
│
├── Active Directory/
├── Backup Recovery/
├── DNS_DHCP/
├── Final_Report/
├── Firewall Security/
├── Monitoring/
│   └── SERVER/
├── Network Infrastructure/
├── Project Overview/
├── Testing Evidence/
│
├── .gitignore
└── README.md
```

## Testing and Evidence

The `Testing Evidence` directory contains screenshots demonstrating practical implementation, including:

- Successful backup and restore.
- Windows Defender Quick Scan.
- DHCP IP configuration.
- DNS testing.
- Domain user login.
- Departmental shared-folder access.
- Access-denied verification.
- pfSense firewall rules.

## Project Limitations

- Microsoft 365 administration was not implemented because a suitable free administrative sandbox was unavailable.
- Veeam Backup was excluded from the project.
- Backup and recovery testing focused on file-level recovery, not bare-metal server recovery.
- Some external DNS tests experienced intermittent timeouts.
- The pfSense HTTP blocking rule was configured but not conclusively verified.

## Learning Outcomes

Through this project, I gained practical experience in:

- Windows Server and Active Directory administration.
- Domain user and security group management.
- DNS, DHCP, and TCP/IP networking.
- Group Policy and access control.
- pfSense firewall configuration.
- Windows security monitoring.
- Backup and recovery procedures.
- PowerShell-based administration and troubleshooting.
- Technical documentation and Git version control.

## Project Type

**Personal Learning Project – System Administration Home Lab**

This project was developed for practical learning and to demonstrate foundational system administration and IT infrastructure management skills.

---

**Repository:** [MyCorp-System-Administration](https://github.com/ImanthaJayashan/MyCorp-System-Administration)

**Author:** Imantha Jayashan

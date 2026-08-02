# System-Administrator-Lab
This lab focuses on fundamental, essential sysadmin skills: Active Directory deployment, User &amp; Group Provisioning, Group Policy Management, Automated PowerShell Scripting, and Basic Monitoring—the exact foundation needed for entry-level IT Support, Helpdesk, or Junior Sysadmin roles.
Here is a publication-ready GitHub `README.md` template designed specifically for a **Beginner System Administrator Lab**.

This lab focuses on fundamental, essential sysadmin skills: **Active Directory deployment, User & Group Provisioning, Group Policy Management, Automated PowerShell Scripting, and Basic Monitoring**—the exact foundation needed for entry-level IT Support, Helpdesk, or Junior Sysadmin roles.

---

```markdown
# Windows Server 2022 Systems Administration Lab: Active Directory, GPO, & Automation

## Executive Summary
In this project, I built an enterprise-style Active Directory domain environment from scratch using **Windows Server 2022** and **Windows 11 Enterprise** virtual machines. The goal of this lab was to simulate real-world sysadmin operational tasks: establishing a domain controller, organizing users into Organizational Units (OUs), enforcing organizational security through Group Policy Objects (GPOs), and automating user onboarding using PowerShell.

To evaluate operational impact, system performance and security configurations were measured across two phases:

1. **Phase 1: Unmanaged Workstation State (Baseline)** — Local user accounts, no domain controls, default Windows security settings, and manual administration.
2. **Phase 2: Managed Active Directory State (Post-Deployment)** — Domain-joined, centralized identity management, strict GPO security baselines, and scripted account provisioning.

---

## Infrastructure Architecture

The network consists of a core Domain Controller running Active Directory Domain Services (AD DS) and DNS, providing management for client workstations across an isolated internal network:


```

---

## Lab Metrics & Administration Comparison

### Systems Management Summary

Observation Window: Unmanaged Workstations vs. Centralized Active Directory

| Administration Task | Unmanaged Baseline State | Domain-Managed State | Efficiency / Operational Takeaway |
| --- | --- | --- | --- |
| **New User Provisioning Time** | ~15 minutes per PC | < 10 seconds (PowerShell) | **98.8% time reduction** via automated Bulk Onboarding |
| **Password Policy Enforcement** | Configured per-device | Enforced Domain-wide | 100% compliance across all workstations instantly |
| **Software & Drive Mapping** | Manual setup per user | Automated via GPO | Zero touch required on end-user endpoints |
| **Administrative Access Control** | Local Admin on each PC | Delegated Admin / LAPS | Eliminates credential theft risk (Pass-the-Hash) |
| **Event Logging & Audit** | Local Event Viewer only | Centralized Event Audit | Audit logs captured for failed logins and privilege use |

---

## System Setup & Implementation Phases

### Phase 1: Domain Infrastructure Deployment

* **Hypervisor Setup:** Provisioned virtual machines using Microsoft Hyper-V / Oracle VirtualBox with an internal isolated virtual network.
* **Server Roles Installed:** Configured Windows Server 2022 with **AD DS**, **DNS**, and **DHCP**.
* **Domain Creation:** Promoted server to Root Domain Controller for `CORP.LOCAL`.

### Phase 2: Active Directory Structure (OU Layout)

Organized objects into a clean, scalable Directory structure reflecting corporate departments:

```text
CORP.LOCAL (Domain Root)
 └── 📁 CORP_Objects
      ├── 📁 Admin_Accounts (Privileged users)
      ├── 📁 Departments
      │    ├── 📁 HR
      │    ├── 📁 IT
      │    ├── 📁 Finance
      │    └── 📁 Sales
      ├── 📁 Workstations (Domain-joined Windows 11 PCs)
      └── 📁 Groups (Security & Distribution lists)

```

---

## Key Sysadmin Projects Built in this Lab

### 1. Group Policy Enforcement (GPO Baselines)

Engineered custom GPOs to enforce corporate security policies across all workstations:

* **Drive Mapping GPO:** Automatically maps network share drives (`\\DC01\SharedData`) based on department membership.
* **Security Baseline GPO:**
* Enforces minimum 14-character passwords with complexity requirements.
* Disables Control Panel and Command Prompt for non-admin users.
* Blocks unauthorized USB mass storage devices to prevent data loss (DLP).



---

### 2. Automated User Provisioning with PowerShell

Rather than manually creating users through Active Directory Users and Computers (ADUC), I authored a PowerShell script to parse a CSV file and automatically create accounts, assign temporary passwords, and place users into their correct OUs and Security Groups.

#### PowerShell Script Snippet: `BulkUserCreation.ps1`

```powershell
# Import Active Directory Module
Import-Module ActiveDirectory

# Path to Employee CSV File
$CsvPath = "C:\LabFiles\NewEmployees.csv"
$UserData = Import-Csv -Path $CsvPath

foreach ($User in $UserData) {
    $Password = ConvertTo-SecureString "P@ssword2026!" -AsPlainText -Force
    $OU = "OU=$($User.Department),OU=Departments,OU=CORP_Objects,DC=CORP,DC=LOCAL"
    
    # Create AD User
    New-ADUser `
        -Name "$($User.FirstName) $($User.LastName)" `
        -GivenName $User.FirstName `
        -Surname $User.LastName `
        -UserPrincipalName "$($User.Username)@corp.local" `
        -SamAccountName $User.Username `
        -Path $OU `
        -AccountPassword $Password `
        -Enabled $true `
        -ChangePasswordAtLogon $true
        
    Write-Host "Successfully created user: $($User.Username) in$OU" -ForegroundColor Green
}

```

---

## Key Lessons Learned

1. **Centralized Control is Mandatory:** Managing settings on individual machines does not scale. Active Directory GPOs allow a sysadmin to update security rules for 1,000 PCs in under 5 minutes.
2. **PowerShell Saves Hundreds of Hours:** Scripting routine tasks (like onboarding/off boarding employees) removes human error and drastically cuts operational costs.
3. **The Importance of DNS in Active Directory:** AD relies almost entirely on DNS. Most domain-join or kerberos authentication failures during the lab were traced back to client network adapters not pointing to the Domain Controller's DNS IP.

---

## Project Artifacts

* `/scripts/` — Automated user creation and off boarding PowerShell scripts.
* `/gpo-reports/` — Exported Group Policy HTML reports showing security settings.
* `/docs/` — Step-by-step setup guides for Domain Controller promotion and Windows 11 domain joins.

[01-active-directory-lab.md](https://github.com/user-attachments/files/30898096/01-active-directory-lab.md)
# Lab 1: Active Directory

*Windows Server 2025 · Azure Free Account · Identity & Access Management*

<a href="https://loom.com/share/e9dee9424b554eb3bbd323273c6eface">
  <img src="https://loom.com/i/2d379cd275b84136abe77a2ab00e69c5?workflows_screenshot=true" width="600" alt="Watch the video walkthrough on Loom">
</a>

**[▶ Watch the video walkthrough on Loom](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface)** — covers VM setup through domain controller promotion (Steps 1–3). Steps 4–6 below were completed following the same build-out but aren't in this particular recording.

## Contents

- [Overview](#overview)
- [What You'll Need](#what-youll-need)
- [Walkthrough](#walkthrough)
  - [Step 1: Get the Free Resources](#step-1-get-the-free-resources)
  - [Step 2: Install Active Directory Domain Services](#step-2-install-active-directory-domain-services)
  - [Step 3: Promote the Server to a Domain Controller](#step-3-promote-the-server-to-a-domain-controller)
  - [Step 4: Build the Organisational Structure](#step-4-build-the-organisational-structure)
  - [Step 5: Configure Group Policy](#step-5-configure-group-policy)
  - [Step 6: Common Help Desk Tasks](#step-6-common-help-desk-tasks)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)
- [Tips for Efficiency](#tips-for-efficiency)
- [Notes to Self](#notes-to-self)

## Overview

This lab builds an Active Directory environment from the ground up: stand up a Windows Server VM in Azure, promote it to a domain controller, then structure the directory with OUs and security groups, create user accounts, lock things down with Group Policy, and practice the help desk tasks (password resets, account unlocks, offboarding, audits) that come with actually owning it. It's the same identity-management pattern most Windows shops run on — and the same concepts (users, groups, roles, policy) carry over almost 1:1 to cloud identity platforms like Entra ID.

## What You'll Need

- An Azure free account (or VirtualBox + the Windows Server 2025 Evaluation ISO, if running locally)
- A Remote Desktop client
- 3–5 hours across a few sessions

## Walkthrough

### Step 1: Get the Free Resources
⏱ [0:59](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface?t=59) · [1:40](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface?t=100) · [3:19](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface?t=199) · [4:42](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface?t=282) · [6:02](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface?t=362) · [7:41](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface?t=461)

Ran the VM in Azure (no local hardware needed — connects via RDP, free within the tier):

<img src="https://loom.com/i/dd21ab04b9c3420bab0a991239d4a8d3?workflows_screenshot=true" width="600" alt="Creating a new VM in the Azure portal">

1. Create a free account at azure.microsoft.com/free and sign in to portal.azure.com
2. Search **Virtual machines** → **Create**

| Setting | Value | Why |
|---|---|---|
| Region | East US | Cheapest region, most available VM sizes under free tier |
| Image | Windows Server 2025 Datacenter — Gen2 | Latest server OS, includes free 180-day evaluation licence |
| Size | `Standard_B2s` (2 vCPU, 4GB RAM) | Smallest size that runs AD comfortably |
| Authentication | Password | Used to RDP in |
| Public inbound ports | Allow RDP (3389) | Required to connect from your local machine |
| OS disk | Standard SSD | Good performance, included in free tier storage |

<img src="https://loom.com/i/2d16aa5dae7443748e669eb8037c131e?workflows_screenshot=true" width="600" alt="Configuring administrator access and cost controls">

3. **Review + Create**, then **Create**

<img src="https://loom.com/i/ebc6ab92840a4025a96b4143b807c1ab?workflows_screenshot=true" width="600" alt="Reviewing configuration before deploying the VM">

**Cost control:** a B2s VM runs ~$0.05/hour. Stopping it (not deleting) at the end of each session pauses compute billing, so the $200 free credit lasts a long time.

**Clipboard fix (do this before connecting):** by default RDP doesn't share your clipboard. Open Remote Desktop → enter the VM's public IP → **Show Options** → **Local Resources** tab → check **Clipboard** under Local devices and resources → **Connect**. If connecting through the browser-based Azure console, clipboard sharing is limited — download the RDP file instead (**Connect → Download RDP File**) and open it with the native Remote Desktop app.

<img src="https://loom.com/i/9d6f4cf1c23d4e34a186a2e6a695ad7c?workflows_screenshot=true" width="600" alt="Connecting to the VM from the Azure portal">

> *VirtualBox is the local alternative if you'd rather not use Azure: free from virtualbox.org, needs 8GB host RAM (4GB for the VM), 60GB disk, and the Windows Server 2025 Evaluation ISO from the Microsoft Evaluation Center.*

### Step 2: Install Active Directory Domain Services
⏱ [10:13](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface?t=613) · [12:17](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface?t=737)

> **Quick context — domain controller:** it's the server everything else on the network trusts to make identity decisions. Every login gets checked against it, every account gets created on it. Once this box is promoted, it's the source of truth for "who is this and what are they allowed to do."

RDP into the VM. Server Manager opens automatically.

<img src="https://loom.com/i/11c2570a31844616857e6364cda3adb2?workflows_screenshot=true" width="600" alt="Installing Active Directory Domain Services through Server Manager">

- **Manage → Add Roles and Features** → click through to **Server Roles** → check **Active Directory Domain Services** → **Add Features** when prompted → **Install**. Takes 2–3 minutes. Click **Close** when done — don't restart yet.

```powershell
# Or install the role directly in PowerShell:
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

**Also install GPMC now** — Step 5 needs the Group Policy Management Console, a separate tool from Active Directory Users and Computers. Installing it later mid-lab means hitting a wall when it's not there.

<img src="https://loom.com/i/6d272ff90b714927965ba07f8209d85c?workflows_screenshot=true" width="600" alt="Installing GPMC via PowerShell">

```powershell
Install-WindowsFeature -Name GPMC
# Then close and reopen Server Manager
```

Once installed, **Group Policy Management** appears in the Tools menu — a separate window from ADUC, not nested inside it.

### Step 3: Promote the Server to a Domain Controller
⏱ [13:28](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface?t=808) · [16:44](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface?t=1004)

> **Quick context — forest vs. domain:** the forest is the whole AD environment, top to bottom. A domain is a named boundary inside it — everything within that boundary (`lab.local` here) gets managed as one unit. A lab or small org is fine with a single domain; bigger enterprises split into several under one forest.

<img src="https://loom.com/i/fa1311a46a3a4839ae8be3bb7f5710ef?workflows_screenshot=true" width="600" alt="Promoting the server to a domain controller">

1. In Server Manager, click the yellow warning flag → **Promote this server to a domain controller**
2. **Add a new forest**, root domain name: `lab.local`
3. Set a DSRM password and write it down (needed for disaster recovery only)
4. Accept the defaults through DNS Options and NetBIOS
5. **Install** — the server restarts automatically when done

```powershell
# Or promote via PowerShell:
Import-Module ADDSDeployment
Install-ADDSForest -DomainName 'lab.local' -DomainNetBiosName 'LAB' `
  -InstallDns:$true `
  -SafeModeAdministratorPassword (ConvertTo-SecureString 'YourDSRMPassword!' -AsPlainText -Force) `
  -Force:$true
```

**What just happened:** a new Active Directory forest called `lab.local` now exists, and this server is its root domain controller — running DNS and acting as the authoritative source for every identity decision on the domain.

<img src="https://loom.com/i/3b87e92e98d54e1fa4662da04633e3e0?workflows_screenshot=true" width="600" alt="Confirming the domain controller setup is complete">

After the restart, confirm AD DS is installed and the promotion completed successfully

<!-- before moving on to Step 4.

### Step 4: Build the Organisational Structure

*Everything from here on was completed as part of the same lab build; this recording doesn't cover it — no timestamps below.*

Open **Active Directory Users and Computers (ADUC)** from the Tools menu.

> **Quick context — OUs:** basically folders inside the directory, used to group users/computers/groups however makes sense (by department here). The payoff is that Group Policy links to an OU, not to individual machines — so everything sitting inside that OU picks up the policy automatically.

```powershell
# Create all 5 OUs at once
New-ADOrganizationalUnit -Name "IT" -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Finance" -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "HR" -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Sales" -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Computers" -Path "DC=lab,DC=local"
```

> **Quick context — security groups:** access gets granted to the group once, not to each person one at a time. Add someone to the group and they instantly inherit whatever it has access to; pull them out and that access is gone just as fast. Standard role-based access pattern.

```powershell
# Create all 4 security groups (Global scope, Security type)
New-ADGroup -Name "IT_Admins" -GroupScope Global -GroupCategory Security -Path "OU=IT,DC=lab,DC=local"
New-ADGroup -Name "Finance_Users" -GroupScope Global -GroupCategory Security -Path "OU=Finance,DC=lab,DC=local"
New-ADGroup -Name "HR_Users" -GroupScope Global -GroupCategory Security -Path "OU=HR,DC=lab,DC=local"
New-ADGroup -Name "Sales_Users" -GroupScope Global -GroupCategory Security -Path "OU=Sales,DC=lab,DC=local"
```

> **Quick context — user accounts:** the actual identity object Windows checks on every login — credentials, group memberships, attributes like department and email. Whatever this account belongs to, group-wise, is what it can touch.

Naming convention: `firstname.lastname`.

```powershell
# IMPORTANT: run this entire block together, not line by line —
# $password must be defined before New-ADUser runs, or PowerShell
# will prompt for Name and the script will fail.

$password = ConvertTo-SecureString "Welcome@2026!" -AsPlainText -Force

New-ADUser -Name "alice.chen" -GivenName "Alice" -Surname "Chen" `
  -SamAccountName "alice.chen" -UserPrincipalName "alice.chen@lab.local" `
  -Path "OU=IT,DC=lab,DC=local" -AccountPassword $password -Enabled $true
New-ADUser -Name "bob.patel" -GivenName "Bob" -Surname "Patel" `
  -SamAccountName "bob.patel" -UserPrincipalName "bob.patel@lab.local" `
  -Path "OU=Finance,DC=lab,DC=local" -AccountPassword $password -Enabled $true
New-ADUser -Name "carol.jones" -GivenName "Carol" -Surname "Jones" `
  -SamAccountName "carol.jones" -UserPrincipalName "carol.jones@lab.local" `
  -Path "OU=HR,DC=lab,DC=local" -AccountPassword $password -Enabled $true
New-ADUser -Name "david.smith" -GivenName "David" -Surname "Smith" `
  -SamAccountName "david.smith" -UserPrincipalName "david.smith@lab.local" `
  -Path "OU=Sales,DC=lab,DC=local" -AccountPassword $password -Enabled $true

Add-ADGroupMember -Identity "IT_Admins" -Members "alice.chen"
Add-ADGroupMember -Identity "Finance_Users" -Members "bob.patel"
Add-ADGroupMember -Identity "HR_Users" -Members "carol.jones"
Add-ADGroupMember -Identity "Sales_Users" -Members "david.smith"
```

### Step 5: Configure Group Policy

Open **Group Policy Management** from the Tools menu.

> **Quick context — GPOs:** a settings bundle that gets pushed to every user/machine inside the OU it's linked to — no touching machines individually. Password requirements, lock-screen timers, USB restrictions, all enforced from one place.

1. Expand **Forest: lab.local → Domains → lab.local**
2. Right-click the **IT** OU → **Create a GPO in this domain and link it here**
3. Name it `IT Security Policy`
4. Right-click the new GPO → **Edit**

| Policy path | Setting | Value | Why |
|---|---|---|---|
| Computer Config → Windows Settings → Security → Account Policies → Password Policy | Minimum password length | `12` | Enforces strong passwords across all IT accounts |
| Computer Config → Windows Settings → Security → Account Policies → Password Policy | Password must meet complexity requirements | Enabled | Requires upper, lower, number, and symbol |
| Computer Config → Windows Settings → Security → Local Policies → Security Options | Interactive logon: Machine inactivity limit | `900 seconds` | Auto-locks screen after 15 minutes |
| Computer Config → Administrative Templates → System → Removable Storage Access | All removable storage classes: Deny all access | Enabled | Prevents data exfiltration via USB drives |

**Test it:** join a second VM to `lab.local`, move its computer account into the IT OU, run `gpupdate /force`, log in as `alice.chen`, and confirm the screen lock policy applies.

### Step 6: Common Help Desk Tasks

The day-one tasks every IT support role expects.

**Reset a password** (always force a change on next login):
```powershell
Set-ADAccountPassword -Identity "bob.patel" -Reset -NewPassword (ConvertTo-SecureString "NewPass@2026!" -AsPlainText -Force)
Set-ADUser -Identity "bob.patel" -ChangePasswordAtLogon $true
```

**Unlock a locked account:**
```powershell
Unlock-ADAccount -Identity "carol.jones"
```

**Disable an account (offboarding)** — disable rather than delete, to preserve history for audits:
```powershell
Disable-ADAccount -Identity "david.smith"

# Find all currently disabled accounts
Search-ADAccount -AccountDisabled | Select-Object Name, SamAccountName
```

**Audit and reporting:**
```powershell
# Accounts with no login in 90 days
$cutoff = (Get-Date).AddDays(-90)
Get-ADUser -Filter {LastLogonDate -lt $cutoff -and Enabled -eq $true} -Properties LastLogonDate | Select-Object Name, LastLogonDate

# Group membership for a specific user
Get-ADPrincipalGroupMembership -Identity "alice.chen" | Select-Object Name
```

## Verification

| Check | Command | Expected result |
|---|---|---|
| Domain controller is running | `Get-ADDomainController` | Returns DC info including forest `lab.local` |
| OUs exist | `Get-ADOrganizationalUnit -Filter *` | Lists all 5 OUs |
| Users exist and are enabled | `Get-ADUser -Filter {Enabled -eq $true}` | Lists the 4 test accounts |
| Group memberships correct | `Get-ADGroupMember -Identity IT_Admins` | Returns `alice.chen` |
| GPO is linked | `Get-GPInheritance -Target 'OU=IT,DC=lab,DC=local'` | Shows `IT Security Policy` as linked |

## Troubleshooting

| Problem | Fix |
|---|---|
| PowerShell prompts for `Name:` when creating users | `$password` wasn't defined before `New-ADUser` ran. Run the entire script block together, `$password` line first. |
| Cannot copy and paste into the VM | RDP client → **Show Options** → **Local Resources** → check **Clipboard**, reconnect. Or use the downloaded RDP file with the native Remote Desktop app instead of the browser console. |
| Promotion fails: DNS conflict | Set the NIC's preferred DNS to `127.0.0.1` before promoting, or use the VM's static IP. |
| Cannot RDP after domain join | Log in as `LAB\Administrator` (domain admin), not just `Administrator`. |
| GPO not applying | Run `gpupdate /force` on the target machine, then `gpresult /r` to see applied policies. |
| User cannot log in after creation | Confirm the account is `Enabled` and `ChangePasswordAtLogon` is set correctly. |
| AD Users and Computers not showing | Run `dsa.msc` from the Run dialog, or `Add-WindowsFeature RSAT-ADDS`. |

## Tips for Efficiency

- Stop the VM (don't delete it) at the end of every session to preserve free-tier credit.
- Download the RDP file and use the native Remote Desktop app instead of the browser console — clipboard sharing works properly.
- Always run the user-creation script as one block — `$password` has to be defined before `New-ADUser` runs.
- Install GPMC right after AD DS, before you need it in Step 5.
- Test each GPO on a second domain-joined machine before considering it done.

## Notes to Self

Keeping this updated as I go so it stays an accurate record of what I actually built and ran, not just a plan.

---

🎥 [Full video walkthrough](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface)

[01-active-directory-lab.md](https://github.com/user-attachments/files/30898096/01-active-directory-lab.md)
# Lab 1: Active Directory

*Windows Server 2025 · Azure Free Account · Identity & Access Management*

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8081a584-f828-4069-bb7b-1d386290d9bc" />

<a href="https://loom.com/share/e9dee9424b554eb3bbd323273c6eface">
  <img src="https://loom.com/i/2d379cd275b84136abe77a2ab00e69c5?workflows_screenshot=true" width="600" alt="Watch the video walkthrough on Loom">
</a>

**[▶ Watch the video walkthrough on Loom](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface)** — covers VM setup through domain controller promotion (Steps 1–3). 
## Contents

- [Overview](#overview)
- [What You'll Need](#what-youll-need)
- [Walkthrough](#walkthrough)
  - [Step 1: Get the Free Resources](#step-1-get-the-free-resources)
  - [Step 2: Install Active Directory Domain Services](#step-2-install-active-directory-domain-services)
  - [Step 3: Promote the Server to a Domain Controller](#step-3-promote-the-server-to-a-domain-controller)

## Overview

This lab builds an Active Directory environment from the ground up: stand up a Windows Server VM in Azure, installing AD Domain Services, Installing GPMC, and promoting Server Manager to a domain controller.

## What You'll Need

- An Azure free account (or VirtualBox + the Windows Server 2025 Evaluation ISO, if running locally)
- A Remote Desktop client
- 3–5 hours across a few sessions

## Walkthrough

### Step 1: Get the Free Resources
⏱ [0:59](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface?t=59) · [1:40](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface?t=100) · [3:19](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface?t=199) · [4:42](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface?t=282) · [6:02](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface?t=362) · [7:41](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface?t=461)

Ran the VM in Azure (no local hardware needed — connects via RDP, free within the tier):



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

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/577690da-3974-46f9-a079-cf47d990e3c3" />

3. **Review + Create**, then **Create**

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f49312c6-5990-4396-a393-e3016dd4e0c5" />


**Cost control:** a B2s VM runs ~$0.05/hour. Stopping it (not deleting) at the end of each session pauses compute billing, so the $200 free credit lasts a long time.

**Clipboard fix (do this before connecting):** by default RDP doesn't share your clipboard. Open Remote Desktop → enter the VM's public IP → **Show Options** → **Local Resources** tab → check **Clipboard** under Local devices and resources → **Connect**. If connecting through the browser-based Azure console, clipboard sharing is limited — download the RDP file instead (**Connect → Download RDP File**) and open it with the native Remote Desktop app.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/237d27e4-3b1e-41a7-ba6e-93340d5b5d3f" />

 
> *VirtualBox is the local alternative if you'd rather not use Azure: free from virtualbox.org, needs 8GB host RAM (4GB for the VM), 60GB disk, and the Windows Server 2025 Evaluation ISO from the Microsoft Evaluation Center.*

### Step 2: Install Active Directory Domain Services
⏱ [10:13](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface?t=613) · [12:17](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface?t=737)

> **Quick context — domain controller:** it's the server everything else on the network trusts to make identity decisions. Every login gets checked against it, every account gets created on it. Once this box is promoted, it's the source of truth for "who is this and what are they allowed to do."

RDP into the VM. Server Manager opens automatically.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2bfffb0a-4a39-4451-87b8-5a7fd19b867e" />


- **Manage → Add Roles and Features** → click through to **Server Roles** → check **Active Directory Domain Services** → **Add Features** when prompted → **Install**. Takes 2–3 minutes. Click **Close** when done — don't restart yet.

```powershell
# Or install the role directly in PowerShell:
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

**Also install GPMC now** — Step 5 needs the Group Policy Management Console, a separate tool from Active Directory Users and Computers. Installing it later mid-lab means hitting a wall when it's not there.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c96cf7e5-f9cc-4fb9-adfd-f73baab2aaee" />


```powershell
Install-WindowsFeature -Name GPMC
# Then close and reopen Server Manager
```

Once installed, **Group Policy Management** appears in the Tools menu — a separate window from ADUC, not nested inside it.

### Step 3: Promote the Server to a Domain Controller
⏱ [13:28](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface?t=808) · [16:44](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface?t=1004)

> **Quick context — forest vs. domain:** the forest is the whole AD environment, top to bottom. A domain is a named boundary inside it — everything within that boundary (`lab.local` here) gets managed as one unit. A lab or small org is fine with a single domain; bigger enterprises split into several under one forest.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a0672a90-a0b9-4dfe-9646-b7dfcb49ab68" />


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

![generated-image-at-00:17:50](https://loom.com/i/3b87e92e98d54e1fa4662da04633e3e0?workflows_screenshot=true)

After the restart, confirm AD DS is installed and the promotion completed successfully


---

🎥 [Full video walkthrough](https://loom.com/share/e9dee9424b554eb3bbd323273c6eface)

# Azure Windows 11 Honeypot & Sentinel SOC Lab

## Project Overview & Objective
A cloud honeypot built in Microsoft Azure to watch real-world RDP brute-force attempts, collect Windows security logs, and map where the traffic is coming from using Microsoft Sentinel. The environment was deployed in the **North Central US** region.

---

## Architecture Diagram
![Architecture Diagram](images/Flow_Diagram.png)

- **Public Internet (Real attackers)** sends inbound traffic (including RDP on port 3389) to the VM's public IP.
- **NSG - Open Inbound** intentionally allows all inbound traffic so scanners and brute-force tools can reach the VM.
- **Windows 11 VM** logs failed logins (**Event ID 4625**) locally with Windows Defender Firewall turned off.
- **Log Analytics Workspace** collects Windows `SecurityEvent` logs through the Azure Monitor Agent (AMA) and a Data Collection Rule (DCR).
- **Microsoft Sentinel (SIEM)** matches attacker IPs against a GeoIP watchlist and plots them on an Attack Map workbook.

---

## Tools & Technologies
- **Cloud Platform:** Microsoft Azure (Resource Group, Virtual Network, Public IP, Network Security Group)
- **Operating System:** Windows 11 Pro
- **Log Collection:** Azure Monitor Agent (AMA), Data Collection Rule (`DCR-Windows`), Log Analytics Workspace (`LAW-SOC-Lab`)
- **SIEM & Visualization:** Microsoft Sentinel, Azure Workbooks, GeoIP Watchlist
- **Query Language & Analysis:** Kusto Query Language (KQL), Windows Event Viewer

---

## Lab Setup & Configuration
1. **Resource Group (`RG_SOC_Lab`):** Put the VM, networking, Log Analytics Workspace, Sentinel, and Workbook inside one resource group.
   
   ![Resource Group Overview](images/Resource_Group_Overview.png)

2. **Exposing the VM (Network & Firewall):**
   - Added a custom Azure Network Security Group (NSG) inbound rule (shown in the red box) allowing **Any** protocol, port, and source IP.

   ![NSG Configuration](images/NSG_Config.png)

   - Turned off Windows Defender Firewall for the **Domain**, **Private**, and **Public** profiles so the VM would accept inbound login attempts.
     
   ![Windows Firewall Settings](images/Firewall_Settings.png)

3. **Log Forwarding & GeoIP Map:**
   - Installed the Azure Monitor Agent and set up `DCR-Windows` to send Windows `SecurityEvent` logs to `LAW-SOC-Lab`.
   - Turned on Microsoft Sentinel in the workspace and uploaded a GeoIP watchlist to build the Attack Map workbook.

---

## Observed Attack Activity & Walkthrough
Instead of running fake attacks, I left the exposed VM online to collect real internet traffic. Over 24 hours, it recorded **10,978 failed login attempts (`Event ID 4625`)** from scanners around the world.

- **Sample Targeted Usernames:** `server`, `admin`, `administrador`, `hp`, `asus`, `it`
- **Top Attacker Locations:**
  - Perth, Australia: **8.65k**
  - Maam, Netherlands: **4.81k**
  - Delhi, India: **1.53k**
  - Kuradani, Japan: **1.1k**
  - Guankou, China: **552**
  - Porto, Portugal: **462**
  - Tan Chau, Vietnam: **318**

### 1. Checking Logs Locally in Windows Event Viewer
Confirming failed RDP logins right on the Windows 11 VM. One example shows `Event ID 4625`, `Account Name: server`, and `Source Network Address: 194.180.48.161`:

![Windows Event Viewer 4625 Logs](images/Event_4625_Logs.png)

### 2. Filtering Logs with KQL
Pulling only failed logins from `SecurityEvent` in Log Analytics and showing the timestamp, targeted account, and attacker IP—10,978 attempts in just 24 hours:

![KQL Log Filtering](images/KQL_Log_Filtering.png)

The query is saved in [`queries/failed-logons-4625.kql`](queries/failed-logons-4625.kql).

### 3. Attack Map in Microsoft Sentinel
Plotting the failed login locations on a Sentinel Attack Map workbook:

![Sentinel Attack Map](images/Attack_Map.png)

---

## Detection & Remediation

### How the Activity Was Detected
- **Windows Logs:** Watched for Event ID **4625** (*An account failed to log on*), specifically repeated failures from outside IP addresses trying common default or admin usernames.
- **KQL in Log Analytics:** Collected the logs in `LAW-SOC-Lab` and ran `SecurityEvent | where EventID == "4625"` to count the attempts, see which usernames were targeted, and pull the attacker IPs for the GeoIP map.

### How to Fix This in a Real Setup
- **Close Open Inbound Access:** Don't leave RDP (port 3389) or `Any/Any` rules open to the public internet. Use **Azure Bastion**, a **VPN**, or **Just-in-Time (JIT) VM Access** instead.
- **Keep the Host Firewall On:** Leave Windows Defender Firewall turned on across all profiles and only allow the specific ports you actually need.
- **Lock Down Accounts:** Turn on **Multi-Factor Authentication (MFA)**, disable or rename default admin accounts, and set up **Account Lockout Policies**.

---

## Challenges & Lessons Learned
- **Sorting Through Noise:** Leaving a VM wide open brings in thousands of failed login attempts within hours. Filtering for `Event ID 4625` and only showing the columns I needed (`TimeGenerated`, `Account`, `IpAddress`) made the logs much easier to read.
- **How Azure Moves Logs:** Connecting the VM, Data Collection Rule (`DCR-Windows`), Log Analytics Workspace, and Sentinel showed me how logs actually get from a machine into a SIEM instead of just sitting in Event Viewer.

---

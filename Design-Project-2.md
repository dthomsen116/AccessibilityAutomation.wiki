# Intro


# Objectives:
Before going into the build doc, I would like to state what the objectives of this project are:
- [x] Create a VLAN for the capstone specific Virtual Machines
- [x] Create the Domain Controller (Windows Server), Firewall (PfSense), and AD Client (Windows 10) Virtual Machines
- [x] Configure the Domain Controller to have Active Directory Services enabled and join the client to the domain
- [x] Create named administrator and client-level users
- [x] Take a Base snapshot of the domain Virtual Machines to have a baseline of operation. 
- [x] Look into the Automation of VM creation within ProxMox

**python**

> - [x] [ProxMoxer](https://github.com/proxmoxer/proxmoxer)
> - [ ] [ProxMoxia](https://github.com/baseblack/Proxmoxia)
> - [ ] [ProxMox-Utils](https://github.com/sitrox/proxmox-utils)
> - [ ] [PMXC](https://github.com/jochumdev/pmxc)

**PowerShell**

> - [ ] [cv4pve-api-powershell](https://raw.githack.com/Corsinvest/cv4pve-api-powershell/master/doc/index.html#New-PveNodesLxcTemplate)


# Build Doc

# Domain Infrastructure Overview

## Network Devices

### pfSense Firewall
- **Hostname:** `pfsense.david.local`
- **eth0 (WAN) IP Address:** `192.168.0.116/24`
- **eth1 (LAN) IP Address:** `10.0.16.116/24`
- **Notes:** pfSense firewall to allow internal network to communicate with the Proxmox server.

## Servers

### Windows Server Domain Controller
- **Hostname:** `DavidDC.capstone.local`
- **IP Address:** `10.0.16.12`
- **Role:** Active Directory Domain Services (AD DS), DNS
- **Additional Notes:** N/A

## Clients

### Windows 10 AD Client
- **Hostname:** `davidAD.capstone.local`
- **IP Address:** `10.0.16.100`
- **Joined to Domain:** `capstone.local`
- **Additional Notes:** Where the script will be ran. 

## Screenshots

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/5ccc59b7-e574-4752-8bc4-a8c37ddae89d)

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/82c4b23f-c7da-414a-bcbf-9049cc65217f)

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/7108c079-8f29-48f0-b1ba-cee2c85aecdc)

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/37421dfd-a7c2-4283-8682-06b678b62165)

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/e884bf79-bb56-40ff-b922-df2ca12b602c)

---

# Script:
- **Language:** `python`
- **Wrapper:** `proxmoxer`
- **Additional Notes:** Navigate [HERE](https://github.com/dthomsen116/AccessibilityAutomation/tree/main/AutoAcc) to check the script folder. 

## Screenshots:

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/dba58056-8758-4ef2-b87c-68e92344c7a2)

> Base script to show connection as well as interaction with the nodes and virtual machines. 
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

## Raw Script Code

'''
from proxmoxer import ProxmoxAPI
import urllib3

urllib3.disable_warnings()

class ProxmoxManager:
    def __init__(self, creds_filename):
        # Initialize the class with credentials and ProxmoxAPI instance
        self.creds = self.readCreds(creds_filename)
        host = self.creds['host']
        self.proxmox = ProxmoxAPI(host, user=self.creds.get('user'), password=self.creds.get('passwd'), verify_ssl=False)

    def readCreds(self, filename):
        try:
            with open(filename, 'r') as file:
                creds = {}
                for line in file:
                    key, value = line.strip().split('=')
                    creds[key.strip()] = value.strip()
                return creds
        except Exception as e:
            print(f"Error reading credentials: {e}")
            return None

    def checkNode(self):
        try:
            # Get the list of nodes
            nodes = self.proxmox("nodes").get()

            print("Connected Nodes:")
            for node in nodes:
                print(f"- {node['node']}:")

                # Get the list of Containers on the node
                containers = self.proxmox(f"nodes/{node['node']}/lxc").get()
                for container in containers:
                    print(f"\t{container['vmid']}. {container['name']} => {container['status']}")

                # Get the list of VMs on the node
                vms = self.proxmox(f"nodes/{node['node']}/qemu").get()
                #print("Virtual Machines on {0}:".format(node['node']))  # Debugging line
                # print(vms)  # Debugging line
                for vm in vms:
                    vname = (f"\t{vm['vmid']}. {vm['name']} => {vm['status']}")
                    print(vname)
        except Exception as e:
            print(f"Error checking nodes: {e}")


    def displayMenu(self):
        print("1. Look at the ProxyBoxy!")  # Add your specific operations here
        print("2. Exit")

    def mainMenu(self):
        while True:
            self.displayMenu()
            choice = input("Enter your choice: ")

            if choice == '1':
                # Add your Proxmox operations here
                self.checkNode()
            elif choice == '2':
                print("Exiting program. Goodbye!")
                break
            else:
                print("Invalid choice. Please try again.")

if __name__ == "__main__":
    creds_filename = 'AutoAcc\creds.txt'
    manager = ProxmoxManager(creds_filename)
    manager.mainMenu()
'''
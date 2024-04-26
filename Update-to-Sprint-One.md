# Sprint 1.5 - [Migration to Local Cloud ESXI]

## Overview

- **Start Date:** [2/12/24]
- **End Date:** [Aiming for 2/18/24]
- **Duration:** [<1 week]


## Progress Reports

- **Daily/Nightly Updates:**
  - **Day 1:**
    - [SysPrep](https://github.com/dthomsen116/AccessibilityAutomation/blob/main/Other/SYS480%20-%20Milestone%202%20AD.pdf) of HyperV Server where capstone environment will be hosted. 
  - **Day 2/3:**
    - Worked with administration to work through a second migration as I was still having issues
    - Hyper-V was not worth this trouble so after talking with Ryan Gillen, I was able to commandeer a spare ESXI that was having issues during [SYS-480](https://github.com/dthomsen116/SYS-480).
    - Troubleshooting as well as a fresh install of ESXI on the system is the final environment where the rest of this project will take place. 
  - **Day 4:** 
    - The benefit to migrating to ESXI and VSphere is that I already have multiple Sys-prepped Virtual machines that I can migrate to the new Vcenter Server for easy setup of a new environment. 
    - Quick deployment of a Firewall, Management box, and Domain Controller, as well as a Web Server.
    - Domain Creation/Joining
    - Custom creation of a vcenter server


![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/558cb897-307a-4a08-8260-3faf01a38d8b)

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/2b7655a6-4f3e-40e4-89c2-fe5ec6f7f671)



## Reflection

- **Successes:**
  - Creation of Domain and VCenter Environment
- **Challenges:**
  - Migration from Hyper-V overall was a drag but I believe this will work much better. 
  - Unsure of if I will use PowerCLI or PyVMomi alongside Vcenter to create a running application. 
- **Improvements for Next Sprint:**
  - [Suggestions for improvement]

---

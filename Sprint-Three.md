# Sprint 3 - [Creation and Deployment]

## Overview

- **Start Date:** 03/04/24
- **End Date:** 3/25/24
- **Duration:** 3 Weeks 

# Main Goal

The main goal of this sprint is to create the main driver file that will incorporate all of the previous functions. This driver file needs to have access to:

- The VCenter server and be able to connect remotely via terminal

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/17ca35e2-057d-4967-aedb-04ccc2ecec06)


- The Modules created within the [PSM1 File](https://github.com/dthomsen116/AccessibilityAutomation/blob/main/Capstone-Utils/PSUtils/cap-utils.psm1)

- The CSV Files from the [CollectSheets.py File](https://github.com/dthomsen116/AccessibilityAutomation/blob/main/Capstone-Utils/CollectSheets.py)


## Progress Reports

- **Updates:**
  - **Update 1:**
    - Creation and Finalizing of the CSV creation script and Google API integration.
    - Script located here: [LINK](https://github.com/dthomsen116/AccessibilityAutomation/blob/main/Capstone-Utils/CollectSheets.py)
    - Takes in the rows of the responses file and creates a firstname.lastname.csv for each individual person so that responses can be stored and reused if necessary. 
  - **Update 2:** 
    - Updated the Kanban Board to more accurately depict the current work that is going on behind the scenes and can be found [HERE](https://github.com/users/dthomsen116/projects/6/views/1)
  - **Update 3:**
    - Requesting an additional drive for VM storage as there will be multiple clones within a testing environment
    - [Creating/SysPrepping](https://github.com/dthomsen116/AccessibilityAutomation/wiki/SYSPRP) the Base Windows 10 template to be cloned. (This was done previous however I am no longer using the same hypervisor and it was lost within the transfer)
    - Updating the [Modules File](https://github.com/dthomsen116/AccessibilityAutomation/wiki/Driver-File-Modules-Needed)
  - **Update 4:**
    -  Created the function that generates the script that will be run for customization for each device. Still needs some fine tuning but it is mostly done with fine tuning done.
    - After this is finalized and creates working scripts, then I can begin creating the ansible script to add it to the startup folder so it runs then deletes itself. Would also like to build the Invoke Commands into ansible to unify all of the commands being remotely run. 
## Sprint-Specific Tasks

- **Task 1:** Create CSV Script
- **Task 2:** Integrate that CSV into a deployment script
- **Task 3:** Create a Driver file that unites all of the scripts and runs everything fluidly.
- **Task 4:** Error corrections and Error Handling within the scripts.
- **Task 5:** Creating the function for creation of customized script
- **Task 6:** Fix this function to work without issue
- **Task 7:** Use Ansible to drop the file in the startup folder and reboot the box
- **Task 8:** Clean up application so that Week 4 can be focused on polish. 


## Reflection

- **Successes:**
  - Created Modules
  - Create runner file for clone creation and config
- **Challenges/Needs to be done.:**
  - Driver File needs to be put together and the settings changing function needs to be created.
  - AD A Records are created, need to include PTR record. 
  - Create a User/temp. password.
  - Integrate the Runner Script into the Driver file
- **Improvements for Next Sprint:**
  - Implement GP and permissions and manage cleanup
  - Polish and clean up 
  - Report Creation

## Meeting Information
Date: 3/18/24
### Project Goals For this week:
- Finish Runner File
- Finish Module Creation
- Fix Invoke Command issue
- Add Domain Joining
- Add User Creation/Temp Pass
### Why? 
The goal is to create an accessible application not just for the employees that need an environment, but additionally, to assist and create ease of access/troubleshooting for the IT Admin who will be operating and maintaining the application. 
### End-goals?
**Create an accessible application throughout the whole process.** 
 > - The IT Admin who has to run it should be able to use/manage it without any accessibility hindrances
 > - The Employee filling out the form will have a fully customized and maintained workstation set to use the settings of their choosing. 
 > - Implementing of this application within the hiring/onboarding process to push the accessibility management onto the workplace, rather than the individuals. 



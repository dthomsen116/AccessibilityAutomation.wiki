# Sprint 1 - [Working Hyper-V and Base Script]

## Overview

- **Start Date:** [1/22/24]
- **End Date:** [2/11/24]
- **Duration:** [2 Weeks]
- **Kanban Link** [[HERE](https://github.com/users/dthomsen116/projects/6)]

## Deliverable Statements

**Sprint One is mainly setting up a slightly changed environment to be prepared to integrate other tools such as a web-form as well as ansible later. I have created a nested Virtualization of HyperV within Proxmox so it is more contained as well as easier/more stable than multiple open-source tools. This sprint will also include the creation/setup of the Web Server that will be utilized in Sprint 2**

## Progress Reports

- **Weekly Updates:**
  - **Week 1:**
  > - Installing HyperV within Proxmox is a choice made in regards to scalability. Proxmox is an open-source Virtual Environment which is utilized in home environments or personal projects (hence why I have been using it for a while).
  > -  HyperV is used more commonly in organizational environments and I believe will help deal with the issues of scalability. 
  > -  Another benefit to using HyperV is very easy integration with PowerCLI. This is both easier and more stable than using an additional open-source tool ([proxmoxer Python Wrapper](https://github.com/proxmoxer/proxmoxer))


  - **Week 2:**
  > - Work on Configuring a whole bunch of services
  >> - AD
  >> - DNS 
  >> - Domain Joining
  >> - HyperV
  >> - NGINX
  > - Create Base Snapshots and Create backups
  > - Networking with Pfsense


  - **Week 3:**
  > - Working on Script Creation and Integration
  > - Begin Work on web form and look into integration/interaction
  > - Sysprep a template windows box
  > - Enable SSH to DC to enable easier DevOp Access. 

## Sprint-Specific Tasks

- [x] **Task 1:** [Install HyperV nested in proxmox]
- [x] **Task 2:** [Begin Script work]
- [x] **Task 3:** [Create a Basic functional Script for common functions (add, delete, edit VMS)]
- [x] **Task 4:** [Deploy/Connect a web server to be utilized in Sprint 2]
- [x] **Task 5:** [AD integration/Box Connections and Working DNS]
- [x] **Task 6:** [Create and Sysprep a windows box to use as a template for future deployments]
- [] **Task 7:** [Clean up and final touches]

## Demonstration

- **Date:** [Demonstration Date]
- **Agenda:**
  - Presentation of Completed Tasks
  - Live Demonstration (if applicable)
  - Feedback and Q&A

## Reflection

- **Successes:**
  - [List of successful outcomes]
- **Challenges:**
  - [List of challenges faced]
- **Improvements for Next Sprint:**
  - [Suggestions for improvement]

## Conclusion

- **Lessons Learned:**
  - [Key takeaways from the sprint]
- **Next Steps:**
  - [Plans for the next sprint]
- **Acknowledgments:**
  - [Recognition for team members' efforts]

---

**Note:** Adjust the placeholders ([...]) with the specific details for each section. Feel free to add or modify sections as needed for your project.

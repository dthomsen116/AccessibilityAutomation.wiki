# Sprint 4 - [Fixing and Polishing]

## Overview

- **Start Date:** [4/1/2024 (no joke!)]
- **End Date:** [4/21/24]
- **Duration:** [3 Weeks]
- **Goal:** [Finish this Project and ensure a working application to demo as a Proof of Concept]

## Objectives
 - [x] Translate the commands to apply settings
  > - Going to create .reg files rather than a ps1 script as it works more reliably and .ps1 was giving me issues. 
  > - [VERY Helpful Site for learning this](https://www.tenforums.com/tutorials/)
  > - Commit [RegEdits](https://github.com/dthomsen116/AccessibilityAutomation/commit/586aaf4fcc5812538c7264a14184e04827368dff)
 -  X  Create an Ansible Script to run the script, create a user, and add to the AD
 - [x] Invoke the Script instead as it is better for one at a time scripts.
 - [ ] GPO / Permissions for Files. 
 - [ ] Clean up / Editing



## Progress Reports

- **Weekly Updates:**
  - **Week 1:**
    - Created/Redid the Runner file to be more clear, concise, and responsive
    - Added some functionality to the modules. 
    - Work on fixing the RegKey Edits to ensure full functionality 
    - (re)Created and Sysprepped a windows base image for testing the full scripts
    - Edit Clone function to use the new base snapshot
  - **Commits:**
    - 4/3: [Link](https://github.com/dthomsen116/AccessibilityAutomation/commit/c545abd7c3ceba2705b520892afe10d6d6eeebb7)

  - **Week 2:**
    - Testing, testing, testing!
    - Fixed Reg Key edit for scaling
    - Working to fix OSK reg key.
    - Creating the ansible script to name, domain join, create domain user, and run the script. 
  - **Week 3:**
    - Finalizing the Creation Script for Reg keys (going worse than I had planned. Doesn't want to work properly so this has been a headache to work with.
    - Additionally, I have been working a lot with Linux [DotFiles](https://github.com/dthomsen116/DotFiles) in order to better understand system customization. This has actually vastly helped with my understanding of config files, however, this knowledge needs to be ported to a windows environment where this is all pretty different. 
    - Once this script is done, all that is left is creation of a Prep Script that can be used to create a user, add it to the domain, and run the customization.
    - Side note: Doing this on linux based systems would definitely be easier on the back end, however this causes issues with the users who have not interfaced with linux before. I believe that adding linux functionality to this would not be too difficult, however it will not fit within the time scope that is set. 
  - **Week 4:**
    - [Form Options Guide](https://github.com/dthomsen116/AccessibilityAutomation/wiki/Form-Options-Guide)
    - [Early Test Run, Soon to be updated](https://github.com/dthomsen116/AccessibilityAutomation/wiki/Test-Run-Through-Examples)
    - [4/17 Commit](https://github.com/dthomsen116/AccessibilityAutomation/commit/c44d562f11cee35494a08e2424ce083552353056)
    - [Final Functionalty update](https://github.com/dthomsen116/AccessibilityAutomation/commit/e91479402846b880b5543350e78c29e3b6c4f34f)
    - [Clean Up](https://github.com/dthomsen116/AccessibilityAutomation/commit/df08a38cf1a9bcceacb0c841101fd1da540b8253)

## Demonstration

[Early Test Run here before script is being invoked](https://github.com/dthomsen116/AccessibilityAutomation/wiki/Test-Run-Through-Examples:)

[Working Demo Of Core Mechanics](https://drive.google.com/file/d/1687ZEoKB7iSaZYYIOQUcbo0O88SFbhLO/view?usp=sharing)

[Code Walkthrough](https://drive.google.com/file/d/1f8sPefUAdRWYDunTE_zzLiJdgm8X6e7x/view?usp=sharing)

Report Example:

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/146b9dc8-dd3e-4695-8fd5-a87c5741e2a2)

---

## Reflection

- **Successes:**
  - Finished the Scripts to edit functions
  - Finished the Runner File to run the functions
  - Finished the Driver File
  - Github Clean up
  - Code Clean up
  - Demo Videos

- **Challenges/Needs to be done:**
  - Multiple different settings had difficulties working properly
    - Cortana
    - High Contrast
    - Sticky Keys
    - Captions

- **Improvements / What I wish I could have added:**
  - Improvements
    - Small coding issues that cause some issues with indexing (very minor issues but they are all much easier to see as the author)
    - I would have liked to include a script that creates the User, adds them to a group, and joins the computer to the domain, however I have run out of time to develop and test this for submission. 
    - Additionally I would have liked to add a GUI that would be more interactive or easy to interface with, but a TUI gets the job done.
    - Lastly, knowing that the application would be run by an IT admin working with the user, I would have liked to change the way the form is formatted within the code as they will likely not be filling out the form on the same computer as the admin. 


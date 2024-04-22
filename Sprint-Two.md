# Sprint 2 - [Form / Script Creation]

## Overview

- **Start Date:** [2/15/23]
- **End Date:** [2/29/24]
- **Duration:** [~4 Weeks]

## Progress Reports

- **Weekly Updates:**
  - **Week 1+ Week 2:**
    - Research and investigate the best/most accessible way to 
      - A) Gather responses on a large series of questions 
      - B) Collect the data in a manageable way. I believe that using a CSV file to store response information, then converting it to an Ansible YAML playbook will be best.
      - C) Figure out where to store this data and have a reliable way to access it. I am doing this with Google Sheets and their integrated API to create and manage a database of users as well as their requested accommodations. 
      - D) Before creation of the webform, I also need to figure out which accessibility settings can be changed from either [Base Windows 11 Settings](https://pureinfotech.com/windows-11-mssettings-uri-commands/) or if utilizing [Microsoft PowerToys](https://learn.microsoft.com/en-us/windows/powertoys/) would allow for additional accessibility features. 

### Sources:

- [In-depth info about WebForms](https://www.w3schools.com/html/html_forms.asp)
- [Sending/Receiving form data ](https://developer.mozilla.org/en-US/docs/Learn/Forms/Sending_and_retrieving_form_data)
- [Your First Form](https://developer.mozilla.org/en-US/docs/Learn/Forms/Your_first_form)
- [Google Sheets API for Powershell](https://jamesachambers.com/modify-google-sheets-using-powershell/)
- [Windows 11 Settings](https://pureinfotech.com/windows-11-mssettings-uri-commands/) 
- [Microsoft PowerToys](https://learn.microsoft.com/en-us/windows/powertoys/) 
- [PS Settings](https://learn.microsoft.com/en-us/windows/uwp/launch-resume/launch-settings-app)
  - **Week 3/4:**
    - Learning and Understanding the Google Developer menu and interface. 
    - Creating a python script that gathers the CSVs from the responses form and creates output files for each member with their selections.
    - Next step is to create the settings changing script. 


## Sprint-Specific Tasks

- **Task 1:** Create a Google form and link it to a Google Sheet
- **Task 2:** Work with the API to create a separate sheet where the information is going to be saved in a neater/more easily accessible way.
- **Task 3:** Manage the transport/import of the CSV files to ensure a working functionality.


## Demonstration

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/82582ebf-bcaa-4d81-be0f-f52775df1f78)

Gathering responses from Google Forms as a Google Sheet and creating a script to gather these users and store their inputs to be called upon later. 

[CollectSheets.py](https://github.com/dthomsen116/AccessibilityAutomation/blob/main/Capstone-Utils/CollectSheets.py)

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/20d834f6-100d-4f78-9357-1c054d8fa70f)

Must be sanitized and stored as firstname_lastname.csv

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/57130317-7758-40cc-b39b-147f09f60fb0)

## Reflection

- **Successes:**
  - Create the Google Sheets parser ([CollectSchhets.py](https://github.com/dthomsen116/AccessibilityAutomation/blob/main/Capstone-Utils/CollectSheets.py))
  - Integrate Google forms to create the data that is then collected into google sheets. 
  - Gather information from the Sheets and convert it into a datatype that is usable (CSV)
  - Create the file for each user after form submission

- **Challenges/Needs to be done.:**
  - Ran into basic syntax issues figuring out how to use the Google API but was not too hard to troubleshoot. 
  - Issue with cached inputs, the process to "cleanse" the sheets is quite a headache. Cant just edit the file and delete the entries so you must delete the sheets and recreate it after erasing the entries. 

- **Improvements for Next Sprint:**
  - Ensure the CSV is clean to be utilized in environment rollout.
  - Make sure the parser can be ran alongside the script without issue or headache.

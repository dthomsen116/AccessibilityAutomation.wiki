1: Fill out the form that is listed in the TUI:

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/8d5373bf-6b48-421c-88c0-3e1240df5832)

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/0d8bc956-edf8-484b-8911-796e775cce56)


2: Select the CSV that is going to be used 

BTS::Grabs the CSV and downloads then indexes them for the administrator to easily differentiate

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/217f0b53-5645-4c3c-9bc7-f768e54e4be7)

3: The CSV is chosen and multiple operations happen:

 - The clone is created as firstname-lastname

 - The clone is then powered on and a configuration script is created


![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/4189748a-e018-4e07-a286-dd6fdc304145)


4: Configuration Script:

BTS:: This is a .reg file that is created to alter registry keys on the device to allow a per-device customization.

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/74ae6818-1017-4c50-86fe-8ab71bc2db31)

(These commands still need a bit of tweaking as they are not perfect yet)


5: Invoke the Script:

 - This is where I have hit a slight road-block as windows will not run a .reg file without an error popping up requiring a response from the user.
![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/1ae95ebc-e135-4256-9a9a-525995de335c)

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/37bb6b3a-3bd3-4595-9404-14619f94a003)

- One Manual Boot Later:

- Settings have not been changed so I try to manually run a script:

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/a7382df8-76e2-4e6a-8457-beb35687118d)

- Press yes:

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/2254ed6d-6c32-4594-a706-94b1b601b523)

- Reboot:

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/04e5af95-1d5d-48db-9b40-3931d6283b80)

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/7463a5c9-95d0-4cc0-8ec7-0ccd5597f14d)


7: The good news: Powershell scripts work through invoke commands so its possible to rewrite the reg keys to be individual powershell scripts and run them that way:

 - Downside: repeating creds...

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/9a179914-77ed-43c9-a70f-e16f4a04d86a)

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/1389d464-9d39-4d6f-8e96-b94be50236f5)






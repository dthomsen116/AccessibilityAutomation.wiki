# Form Assistance

## Narrator

Selecting the Narrator option, will enable the Narrator application to launch on startup, allowing the user to utilize it as soon as they are logged in. 

### Links: 
- [Microsoft Link](https://support.microsoft.com/en-us/windows/complete-guide-to-narrator-e4397a0d-ef4f-b386-d8ae-c172f109bdb1#WindowsVersion=Windows_10) 
- [Registry Information](https://www.tenforums.com/tutorials/113747-turn-off-start-narrator-before-sign-windows-10-a.html)

## Screenshots:

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/a3f49d5a-2476-464b-9034-8e3f8e3f9386)


## Screen Scaling

This is done through manual editing of registry keys, where the scale is based on DPI or dots per inch, a standardized measure of pixel density. 

The code I have written allows for this to be easily adjusted for redeployment if the end-user does not like the outcome of the scale.
### Links: 
- [Microsoft Link](https://support.microsoft.com/en-us/windows/view-display-settings-in-windows-37f0e05e-98a9-474c-317a-e85422daa8bb#WindowsVersion=Windows_10)
- [Very helpful info about Registry Keys](https://www.tenforums.com/tutorials/5990-change-dpi-scaling-level-displays-windows-10-a.html#:~:text=Select%20(dot)%20Decimal%2C%20type%20in%20the%20value%20data%20from%20the%20table%20below%20for%20the%20DPI%20scaling%20level%20you%20want%2C%20and%20click/tap%20on%20OK.%20(see%20screenshot%20below)) 

## Screenshots:

Default:

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/615fd57c-153c-45a7-9b1b-62b849925ca3)

After Script Defaults:

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/a8dd3142-fde1-4684-b661-41ee25126227)

## Extra

```ps1
# Define the registry path
$registryPath = "HKCU:\Control Panel\Desktop"

# Define the values to set
$dpiScalingVerValue = 0x00000125
$logPixelsValue = 0x00000096
$win8DpiScalingValue = 0x00000001

# Set the registry values
New-ItemProperty -Path $registryPath -Name "DpiScalingVer" -Value $dpiScalingVerValue -PropertyType DWord -Force
New-ItemProperty -Path $registryPath -Name "LogPixels" -Value $logPixelsValue -PropertyType DWord -Force
New-ItemProperty -Path $registryPath -Name "Win8DpiScaling" -Value $win8DpiScalingValue -PropertyType DWord -Force

```

The values in the "Define Values" section are able to be changed according to the graph pictured here:

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/32d78273-2568-4d9f-8d26-fd377f4c48d8)


## Magnifier

### Links: 
- [Microsoft Link](https://support.microsoft.com/en-us/windows/use-magnifier-to-make-things-on-the-screen-easier-to-see-414948ba-8b1c-d3bd-8615-0e5e32204198#WindowsVersion=Windows_10) 

## Screenshots:
![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/50a8a24a-1516-4501-bf41-43c6e504406b)


## On Screen Keyboard (OSK)

### Links: 
- [Microsoft Link](https://support.microsoft.com/en-us/windows/use-the-on-screen-keyboard-osk-to-type-ecbb5e08-5b4e-d8c8-f794-81dbf896267a#ID0EBBD=Windows_10) 

## Screenshots

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/55485254-40d7-4938-8495-c1cb406bdbaf) 

## Dark Mode

### Links: 
- [Enabling Dark Mode Powershell](https://joonro.github.io/blog/posts/windows-10-enable-dark-mode-posh/) 

## Screenshots

Light Mode:

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/66694608-e1b9-4cfa-bea3-1ea839268ecb)

Dark Mode: 

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/bc4e80f2-e581-40e9-9bde-73465ac1f6fc)

# Visual Audio Alerts

Lastly is the use of Visual Audio Alerts. This is a tool that is used in order to change the audio alerts into a visual alert such as a screen flash or a window flash. Screenshots of this are quite difficult to take, but read the links below for more information. 


## Links

[Microsoft Link](https://support.microsoft.com/en-gb/windows/use-text-or-visual-alternative-to-sounds-a3647644-1e14-27b1-71bd-889d6d4e1bdb#WindowsVersion=Windows_10)
[Regedit Info](https://www.tenforums.com/tutorials/71209-turn-off-sound-sentry-visual-notifications-windows-10-a.html)

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/32a14e69-a7bb-44bf-b3aa-5ca89f6bbd68)

## Languages

This option was added to allow users to specify which language layouts are added to the machine based on user preference. I have included the most common windows language packs but more are available and able to be added with relative ease.

[Microsoft Link](https://support.microsoft.com/en-us/windows/choose-language-settings-for-your-keyboard-websites-and-apps-63365a5d-0c1d-bdd1-247f-c83b0e73d834#WindowsVersion=Windows_10)

![image](https://github.com/dthomsen116/AccessibilityAutomation/assets/71229951/fd8fe0d5-1368-4d47-bed7-b7d0bbd1f1a5)


## Additional Configurations

This option was included to give the user a chance to ask for any specific software or hardware they may need. This can be anything from a Screen-reader software, a Braille keyboard, A pair of headphones for workstation use, etc. Anything that the user may need can be entered and installed manually after base configuration. 





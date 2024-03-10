([back to Matter Advanced Bridge main page](https://github.com/kkossev/Hubitat/wiki/Matter-Advanced-Bridge))

# Matter Advanced Bridge - Installation


The 'Matter Advanced Bridge' custom driver is now available for alpha testing.

The recommended installation method is via HPM - search for Matter : 

![image](https://github.com/kkossev/Hubitat/assets/6189950/904e634a-3433-4182-a73a-bb2e38737f0a)
Please use HPM version 1.9.2 or newer!


The driver can also be installed manually from GitHub as a Bundle Zip-ed package : 

https://github.com/kkossev/Hubitat/raw/development/Drivers/Matter%20Advanced%20Bridge/MatterAdvancedBridge.zip 


**Save the ZIP file on your PC** and then use the HE Bindles -> Import function : 

[details="Import Zip file"]
![image](https://github.com/kkossev/Hubitat/assets/6189950/7de68b48-6f01-431f-9706-75eea13ff8f6)
[/details]

---------------- 

The plans are to make this driver available for public testing in mid-March 2024.

![image](https://github.com/kkossev/Hubitat/assets/6189950/0ed66df9-8b4d-47a1-979c-88f0bbee02bd)


These are the manual steps that must be followed :

**Installation steps**: 

1. Add the Zemismart M1 hub to your Smart Life account.
2. Add at least one Tuya Zigbee device via the Zemismart hub
3. Pair the Zemismart M1 hub to Hubitat C-8 as a standard Matter device.
4. The default 'Device' driver should be assigned automatically. 
If you click on the "Get Info" button of the 'Device' driver, you should see at least one fingerprint shown in HE live logs : 
[details="Device driver Fingerprints"]
![image](https://github.com/kkossev/Hubitat/assets/6189950/1709c9bd-aa6f-48f0-977a-47af39d87110)
[/details]

5. Manually change the driver to 'Matter Advanced Bridge'
6. Click on the 'Save Preferences' button.

[details="Save Preferences"]
![image](https://github.com/kkossev/Hubitat/assets/6189950/98befa83-d144-46bd-bb49-484511fff337)
[/details]

7. Click on the 'Initialize' button, then hit F5 to refresh the web page - it should look like this : 

[details="Initialize"]
![image](https://github.com/kkossev/Hubitat/assets/6189950/95a11bb7-fa24-4523-b194-32d0f4f2aa59)
[/details]

8. Discovery

Discovering the Matter Bridge capabilities and all the bridged devices' capabilities are automated.  All you need to do is click on the "Discover All" button and wait for the discovery process to finish : 
![image](https://github.com/kkossev/Hubitat/assets/6189950/fe4c32b7-c628-415f-9d29-efe7eef86da4)


The final result of all these steps should be a State Variable named 'Subscriptions' filled in (first press the 'F5' key to refresh the browser) : 
[details="Subscriptions State Variable"]
![image](https://github.com/kkossev/Hubitat/assets/6189950/59eac923-7bd8-4c41-b828-b29c3d5ee699)
[/details]


---------------

Depending on the number of bridged devices, the discovery process may take up to several minutes.


-------------
[next page](https://github.com/kkossev/Hubitat/wiki/Matter-Advanced-Bridge-%E2%80%90-Commands-and-States)

([back to Matter Advanced Bridge main page](https://github.com/kkossev/Hubitat/wiki/Matter-Advanced-Bridge))

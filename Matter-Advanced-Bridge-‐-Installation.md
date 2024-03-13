([back to Matter Advanced Bridge main page](https://github.com/kkossev/Hubitat/wiki/Matter-Advanced-Bridge))

# Matter Advanced Bridge - Installation
_(last updated 2024-03-13)_

The 'Matter Advanced Bridge' custom driver for Hubitat Elevation platform is now released.

The recommended installation method is via HPM - search for 'Matter Advanced Bridge' : 
![image](https://github.com/kkossev/Hubitat/assets/6189950/3e61c6c0-b844-4162-ab36-fb139e4447f7)


**Please use HPM version 1.9.2 or newer!**


The driver can also be installed manually from GitHub as a Bundle Zip-ed package : 

https://github.com/kkossev/Hubitat---Matter-Advanced-Bridge/raw/main/MatterAdvancedBridge.zip 


**Save the ZIP file on your PC** and then use the HE Bindles -> Import function : 

![image](https://github.com/kkossev/Hubitat/assets/6189950/7de68b48-6f01-431f-9706-75eea13ff8f6)

---------------- 


![image](https://github.com/kkossev/Hubitat/assets/6189950/a84a84bc-5e9b-4507-a8bd-768c57ad99de)

-------------------

These are the manual steps that must be followed when bridging a Tuya Matter hub :

**Installation steps**: 

1. Add the Tuya (Zemismart M1) hub to your Smart Life account.
2. Add at least one Tuya Zigbee device via the hub.
3. Pair the Tuya Matter bridge hub to Hubitat C-8 as a standard Matter device.
4. The default 'Device' driver should be assigned automatically. 
If you click on the "Get Info" button of the 'Device' driver, you should see at least one fingerprint shown in HE live logs : 
[details="Device driver Fingerprints"]
![image](https://github.com/kkossev/Hubitat/assets/6189950/1709c9bd-aa6f-48f0-977a-47af39d87110)
[/details]

5. Manually change the driver to 'Matter Advanced Bridge'
6. Click on the 'Save Preferences' button.

![image](https://github.com/kkossev/Hubitat/assets/6189950/98befa83-d144-46bd-bb49-484511fff337)


7. Click on the 'Initialize' button, then hit F5 to refresh the web page - it should look like this : 

![image](https://github.com/kkossev/Hubitat/assets/6189950/95a11bb7-fa24-4523-b194-32d0f4f2aa59)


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

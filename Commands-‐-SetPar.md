_last edited 2024-05-20_

## SetPar

It is possible to create an RM5 rule to dynamically set the sensor parameters - for example, to extend the fading time during the night when it is expected to detect a sleeping person. 

Click on the SetPar button (without any parameters)

![image](https://github.com/kkossev/Hubitat/assets/6189950/9d337346-36e3-434a-9bdc-ca6f1ca83351)


The list of the available parameters (Preferences) that can be set will be dumped in the live logs:

![image](https://github.com/kkossev/Hubitat/assets/6189950/3d732278-998a-4a16-bd16-4f934c313d8d)

In RM5:
* choose 'Run Custom Action',  
* capability of action device * Motion,
*  select custom command 'setPar'
* add parameter of a type String, string value : fadingTime (or radarSensitivity)
* add another parameter of a **type String**, string value : value 15 (seconds)

![image](https://github.com/kkossev/Hubitat/assets/6189950/1f74b4f8-a78a-4956-9a48-d09fa77f654c)

Note, that the custom action setPar parameters **must be of a type String**.

Then you can add as a trigger a specific time of the day to automatically change the sensitivity and the fading time of the radar.

---------------
back to https://github.com/kkossev/Hubitat/wiki/Tuya-Zigbee-mmWave-Sensor#commands

back to https://github.com/kkossev/Hubitat/wiki 

### Tuya Zigbee Control Screen Panel
*last updated 2024/04/11*

There is a new interesting Tuya toy available on AliExpress : 

![image](https://github.com/kkossev/Hubitat/assets/6189950/d3a67a08-bc71-49f0-a671-67ab4a9140aa)


Unlike the previous gadgets that visually look the same, this one is not a Tuya Zigbee gateway!
It is a Zigbee device with 1,2,3 or 4 inbuilt relays and dimmers, and the most interesting - an LCD display that actually sends Zigbee commands when the different screen controls are clicked!

This means it will be possible to incorporate it in HE and use the screen controls to operate other existing HE devices! 

I ordered mine from here : [(link)](https://s.click.aliexpress.com/e/_DmTJqwV)

There are five different configurations, the second is very interesting, it has 2 x relay and 2 x dimmer outputs. Unfortunately, it comes in an 'Asia base' box (65x65mm) which is not suitable for the wall boxes used in EU :( 

* endpointId: 01
* application: 40
* inClusters: 0004,0005,EF00,0000
* manufacturer: _TZE200_vm1gyrso
* model: TS0601
* outClusters: 0019,000A
* softwareBuild:
* tuyaVersion: 1.0.0

----------

#### Preferences : 
* **Enable descriptionText logging** - default is enabled. The tested motors do not send updates very frequently, so it is recommended to keep the description text logging on.
* **Enable debug logging** - default is disabled. Turn it on if the developer asks you to provide extra debugging data. The debug logging will be turned off automatically after 24 hours.


---------------

![image](https://github.com/kkossev/Hubitat/assets/6189950/e3182c0e-85e7-4468-abb1-16a6d1c52a86)

| Button # |     description      |
|:---------|---------------------:|
| 5        |  Full-on mode        |
| 6        |  Full-off mode       |
| 7        | Viewing mode                     |
| 8        | Meeting mode                     |
| 9        | Sleeping mode                     |
| 10       | Coffee break mode                     |
|          |                      |
| 18       | Unknown 1                     |
| 19       | Unknown 2                     |
| 20       | Unknown 3                     |
| 21       | Unknown 4                     |

----------------------------

![image](https://github.com/kkossev/Hubitat/assets/6189950/5401d346-c9de-49f6-8a3b-07b8037cac04)

![image](https://github.com/kkossev/Hubitat/assets/6189950/0ab8e88b-6824-418f-94f7-b5050cd4c1fb)

-----------------

![image](https://github.com/kkossev/Hubitat/assets/6189950/064bf27e-acd4-4002-a83a-f47f68458bee)

| Button # |     description      |
|:---------|---------------------:|
| 104        |  Smart Curtain button 1       |
| 105         | Smart Curtain button 2                     |
| 106        | Smart Curtain button 3                     |
|          |                      |

-----------------

| Button # |     description      |
|:---------|---------------------:|
| 110         | Smart Blind button 1                     |
| 111         | Smart Blind button 2                     |
| 112         | Smart Blind button 3                     |
|          |                      |


-----------------

| Button # |     description      |
|:---------|---------------------:|
| 113         | Projector button 1                     |
| 114         | Projector button 2                     |
|          |                      |


-----------------

| Button # |     description      |
|:---------|---------------------:|
| 124         | Air Conditioner button 4 (ON)                    |
| 125        | Air Conditioner button 1 (OFF)                     |
| 126         | Air Conditioner button 2 (Cooling)                     |
| 127         |  Air Conditioner button 3 (Heating)                    |






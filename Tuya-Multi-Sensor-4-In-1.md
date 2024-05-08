_last edited: 2024-05-08_

## Tuya Multi Sensor 4 In 1

# IMPORTANT : 
**As [announced earlier](https://community.hubitat.com/t/release-tuya-zigbee-multi-sensor-4-in-1-pir-motion-sensors-w-healthstatus/92441/1040), the size of the "[Tuya Multi-Sensor 4 In 1](https://community.hubitat.com/t/release-tuya-zigbee-multi-sensor-4-in-1-pir-motion-sensors-w-healthstatus/92441/1)" driver became too large, and it is impossible to add new devices to it. All the support for the mmWave sensors is now moved to the new [Tuya Zigbee mmWave Sensor](https://github.com/kkossev/Hubitat/wiki/Tuya-Zigbee-mmWave-Sensor)**

**If your Tuya (or other brand) mmWave 'presence' sensor works OK with the 4-in-1 driver you are using, it is not obligatory to move to this new driver now.**

**However, any improvements and new models will be added to the new [Tuya Zigbee mmWave Sensor](https://github.com/kkossev/Hubitat/wiki/Tuya-Zigbee-mmWave-Sensor) driver only. The old 4-in-1 code is in a process of stripping down to support only the basic 'motion active' / 'motion inactive' events, without any extra features. I must do this to free up code space for adding new Tuya PIR motion sensor models into the 4-in-1 driver. If someone accidentally updates the old 4-in-1 driver, there will be a warning and link to instructions on transitioning to the new mmWave sensors driver.**

![image](https://github.com/kkossev/Hubitat/assets/6189950/30fbb879-26e6-4e82-88cf-92fda5f232e5)

**Please use the community [Hubitat Package Manager](https://community.hubitat.com/t/release-hubitat-package-manager-hpm-hubitatcommunity/94471) (HPM) to install the new driver - search for 'Tuya Zigbee mmWave Sensor'. Once installed using HPM, please update to the latest development branch version manually.**

**The transition of the settings (the Preferences) from the old '4 in 1' to the new 'Tuya Zigbee mmWave Sensor ' should be done automatically.**

In case of any problems, please post in the [4 in 1](https://community.hubitat.com/t/release-tuya-zigbee-multi-sensor-4-in-1-pir-motion-sensors-w-healthstatus/92441/1) thread.


----------------------

### Hubitat community forum thread 
https://community.hubitat.com/t/release-tuya-zigbee-multi-sensor-4-in-1-pir-motion-sensors-w-healthstatus/92441/1 

### GitHub link
https://github.com/kkossev/Hubitat/tree/main/Drivers/Tuya%20Multi%20Sensor%204%20In%201

-----------------------------

-----------------------------

back to https://github.com/kkossev/Hubitat/wiki

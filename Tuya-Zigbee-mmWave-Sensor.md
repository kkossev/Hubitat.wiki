_last edited 2024-05-06_

* ### Why a new driver?
As [announced earlier](https://community.hubitat.com/t/release-tuya-zigbee-multi-sensor-4-in-1-pir-motion-sensors-w-healthstatus/92441/1040), the size of the "[Tuya Multi-Sensor 4 In 1](https://community.hubitat.com/t/release-tuya-zigbee-multi-sensor-4-in-1-pir-motion-sensors-w-healthstatus/92441/1)" driver became too large, and it is impossible to add new devices to it. All the support for the mmWave sensors is now moved to this new drver.

Any improvements and new models will be added to this new driver only. The old 4-in-1 code is in the process of stripping down to support only the basic 'motion active' / 'motion inactive' events without any extra features. I must do this to free up code space for adding new Tuya PIR motion sensor models into the 4-in-1 driver. If someone accidentally updates the old 4-in-1 driver, there will be a warning and link to instructions on transitioning to the new mmWave sensors driver.**

* ### Installation as a new driver
Please use the community [Hubitat Package Manager](https://community.hubitat.com/t/release-hubitat-package-manager-hpm-hubitatcommunity/94471) (HPM) to install the new driver - search for 'Tuya Zigbee mmWave Sensor'. Once installed using HPM, please update to the latest development branch version manually.

* ### MatchUp in HPM
If you have already installed this driver manually, do a 'MatchUp' in HPM.
In case of problems, see [this link](https://github.com/kkossev/Hubitat/wiki/Hubitat-How-To-:-Delete-Duplicated-Drivers).

* ### Driver structure
To easily handle a dozen different Tuya mmWave sensors, all devices are described as static data structures called 'Device Profile.'
When a detailed documentation [(WIP)](https://github.com/kkossev/Hubitat/wiki/DeviceProfilesV3) is available sometime in the future, it may become possible that the adding of new 'presence' sensors be done by experienced Hubitat users, with little or no knowledge of Groovy... (dreaming)

### Supported mmWave sensors
The currently supported mmWave sensors list is available in the [second post](https://community.hubitat.com/t/alpha-tuya-zigbee-mmwave-sensors-moving-the-code-from-the-tuya-4-in-1-driver/137410/2?u=kkossev) in the Hubitat Community forum thread.

### Configuration


### Current States

### Commands

### State Variables

### Troubleshooting

### Adding new mmWave sensors models/manufacturers


---------------

back to https://github.com/kkossev/Hubitat/wiki 

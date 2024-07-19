(Almost) All of my drivers support the **healthStatus **attribute. It may have the following values:
* **online **- the device is online to the HE hub
* **offline **- the device is offline (not paired, disconnected) to the HE hub
* **unknown **- health status is unknown to the driver.

![изображение](https://github.com/kkossev/Hubitat/assets/6189950/60b910ba-be4e-4ba5-8aed-2c1a0fbfda5b)

How it works?

The healthStatus attribute is initally set to 'unknown' when the driver is installed for a first time. 
As soon as any Zigbee packet is received from the device, the heathStatus is set to '**online**'. Then, a deviceHealthCheck timer is started. If nothing was received from the device for three consecutive deviceHealthCheck periods, it is considered that the device has dropped of the network and the healthStatus attribute is set to **offline**.

The activity checking period is configurable : 

![изображение](https://github.com/kkossev/Hubitat/assets/6189950/eb336d12-b56c-46c3-b2ac-5958b7fdbfc1)

For most of the devices the default activity checking period is once per 4 hours, i.e. a device that has dropped off the network will be marked as offline after 12 hours.

![изображение](https://github.com/kkossev/Hubitat/assets/6189950/160e14f3-deae-441a-94fc-f7237a10973c)


See [[Project] Device Health Status [Tuya, Aqara, Ikea, Sonoff, Lidl, ThirdReality and others] ](https://community.hubitat.com/t/project-device-health-status-tuya-aqara-ikea-sonoff-lidl-thirdreality-and-others/111817/44) for more Hubitat community drivers that support the **healthCheck **attribute.



---------------

back to [How To](https://github.com/kkossev/Hubitat/wiki/How%E2%80%90To#-how-to-check-the-device-online-offline-healthstatus)

back to [Wiki Home](https://github.com/kkossev/Hubitat/wiki )

### Window Covering devices
*last updated 2024/02/25*

tested devices : 
* Zemismart TS0601 _TZE200_68nvbio9 ZM85EL-1Z Smart Blind Bean Chain Motor 
<br>(Note: the same Zigbbee controller model/manufacturer can be found as a [Rechargable Tubular Roller Shade Motor](https://zigbee.blakadder.com/Zemismart_ZM16EL.html) - it's a big mess with the models/manufacturers here .. :( )


----------

WindowCovering devices exposed via Matter Bridges will be assigned the custom 'Matter Generic Component Window Shade' driver, which is part of the Matter Advanced Bridge package. As Zemismart motors are not following the Matter standards (in a similar way that they are not following the Zigbee standard), the driver has a bunch of 'preferences' used as a workaround for Zemismart and Tuya bugs.

#### Preferences : 
* **Enable descriptionText logging** - default is enabled.
* **Enable debug logging** - default is disabled. Turn it on if the developer asks you to provide extra debugging data. The debug logging will be turned off automatically after 24 hours.
* **Maximum travel time** - default is 15 seconds. Used as a timeout to determine the final open/closed/partially closed position of the motor in the cases when the device does not report the final position.
* **Position delta** - default is 5%.
* **Substitute Open/Close w/ setPosition** - default is disabled.
* **Reverse Position Reports** - default is disabled.
* **Reverse Target and Current Position** - default is disabled.

---------------




##### TS0601 _TZE200_68nvbio9 ZM85EL-1Z Smart Blind Bean Chain Motor
Preferences: Substitute Open/Close w/ setPosition: true; Reverse Position Reports: true; Reverse Target and Current Position: true
| Command                 | received data                |          result                   |
|:------------------------|:----------------------------:|----------------------------------:|
| SmartLife - Open        |                              |                                   |
| Remote    - Open        |                              |                                   |
| Hubitat   - Open        |                              |                                   |
| SmartLife - Close       |                              |                                   |
| Remote    - Close       |                              |                                   |
| Hubitat   - Close       |                              |                                   |
| SmartLife - Stop        |                              |                                   |
| Remote    - Stop        |                              |                                   |
| Hubitat   - Stop        |                              |                                   |
| SmartLife - setPosition |                              |                                   |
| Remote    - setPosition |                              |                                   |
| Hubitat   - setPosition |                              |                                   |



([back to Matter Advanced Bridge main page](https://github.com/kkossev/Hubitat/wiki/Matter-Advanced-Bridge))

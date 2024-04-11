### Tuya Zigbee Control Screen Panel
*last updated 2024/04/11*

tested devices : 
* Zemismart TS0601 _TZE200_68nvbio9 ZM85EL-1Z Smart Blind Bean Chain Motor 
<br>(Note: the same Zigbbee controller model/manufacturer can be found as a [Rechargable Tubular Roller Shade Motor](https://zigbee.blakadder.com/Zemismart_ZM16EL.html) - it's a big mess with the models/manufacturers here .. :( )


----------

WindowCovering devices exposed via Matter Bridges will be assigned the custom 'Matter Generic Component Window Shade' driver, which is part of the Matter Advanced Bridge package. As Zemismart motors are not following the Matter standards (in a similar way that they are not following the Zigbee standard), the driver has a bunch of 'preferences' used as a workaround for Zemismart and Tuya bugs.

#### Preferences : 
* **Enable descriptionText logging** - default is enabled. The tested motors do not send updates very frequently, so it is recommended to keep the description text logging on.
* **Enable debug logging** - default is disabled. Turn it on if the developer asks you to provide extra debugging data. The debug logging will be turned off automatically after 24 hours.


---------------



| Button # |     description      |
|:---------|---------------------:|
| 5        |  Full-on mode        |
| 6        |  Full-off mode       |
|          |                      |
|          |                      |
|          |                      |
|          |                      |
|          |                      |



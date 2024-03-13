
### <b>Aqara E1 Hub as Matter Bridge</b>
*last updated 2024/02/20*

|Device Type                |         Status               |          Remarks                  |
|:--------------------------|:----------------------------:|----------------------------------:|
| Relays - On/Off           | working OK - tested          | Aqara Double Rocker H1 EU         |
| Plugs - On/Off            | working OK - tested          | Aqara Smart Plug EU               |
| Bulbs - On/Off            | working OK - tested          | Aqara LED Strip T1                |
| Bulbs - level control     | working OK - tested          | Aqara LED Strip T1                |
| Bulbs - CT control        | working OK - tested          | Aqara LED Strip T1                |
| Bulbs - RGBW control      | working OK - tested          | Aqara LED Strip T1 (*colorMode is wrong!)|
| Motion Sensors            | working OK - tested          | Aqara P1 Motion Sensor, Xiaomi    |
| Vibration Sensors         | working OK - tested          | Aqara Vibration Sensor (as motion sensor) |
| Temperature Sensor        | working OK - tested          | Aqara Temperature and Humidity Sensor T1, Aqara TVOC sensor   |
| Humidity Sensor           | working OK - tested          | Aqara Temperature and Humidity Sensor T1, Aqara TVOC sensor   |
| Light Sensor T1           | working OK - tested          |Aqara Light Detection Sensor T1    |
| Aqara Cube T1 Pro         | OK (exposed as 6 x OnOff)    | Aqara Cube T1 Pro                 |
| Battery Level reporting   | working OK - tested          | as individual Battery device or part of an existing child device|
| Aqara Curtain Motor       | working OK - tested          | Aqara Curtain Motor               |
|:--------------------------|:----------------------------:|----------------------------------:|
| Thermostats               | TODO (partially implemented) |  Aqara thermostat E1 (TRV) - TODO |
| Aqara Door Lock           | partially working (status only) |  Aqara U100                    |
| Smart Pet Feeder          | partially working (motion only) |  depends on lock and button implementations |
| Door and Window Sensor    | TODO - check it!             |Aqara Door and Window Sensor, old and T1   |
| Wireless Remote Switch    | TODO  (not implemented yet)  | Aqara Double Rocker H1 - CRASHES! |
| Wireless button           | TODO  (not implemented yet)  | Xiaomi/Lumi            - CRASHES! |
| Wired Remote Switch       | TODO  (not implemented yet)  | not imlemented                    |
|:--------------------------|:----------------------------:|-----------------------------------:|
| Presence sensor FP1       | NOT working (not exposed via Matter)    | Aqara FP1              |
| Presence sensor FP2       | NOT working (not exposed via Matter)    | Aqara FP2              |
| PM 2.5                    | NOT working (not exposed via Matter)    | Aqara TVOC sensor      |
| Atmosheric pressure       | NOT working (not exposed via Matter)    | Aqara TVOC sensor      |
| Light Detector T1         | NOT working (not exposed via Matter??)  | not tested             |
| Xiaomi(Lumi) Light Sensor | NOT working (not exposed via Matter  )  | Xiaomi(Lumi) Light Sensor|
| Smoke Detectors           | NOT working (not exposed via Matter).   | Aqara Smart Smoke Detector|
| Wateer Leak Sensors       | NOT working (not exposed via Matter)    | Aqara Water Leak Sensor|
|:--------------------------|:---------------------------------------:|-----------------------:|
| Aqara Dimmers             | Unknown                |   not tested / not implemented          |
| Smart Natural Gas Detector| Unknown                |   not tested / not implemented          |
|:--------------------------|:----------------------:|----------------------------------------:|

---------------------
([back to Matter Advanced Bridge main page](https://github.com/kkossev/Hubitat/wiki/Matter-Advanced-Bridge))
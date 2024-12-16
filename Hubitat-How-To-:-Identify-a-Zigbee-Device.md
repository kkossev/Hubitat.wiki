Every Zigbee device is uniquely identified by its Zigbee Model and Zigbee Manufacturer.

To find your device details : 
1. Click on the 'Devices' in the vertical HE menu on the left side.
2. Find your device and click on the Device Label (Name)
3. Scroll down to the bottom of the web page.

The screenshot below shows the Zigbee Device Details of a typical Zigbee device : 
![image](https://github.com/user-attachments/assets/18674958-283f-447e-a88c-0cb0d56e0ed6)

-------------

The screenshot below shows the Zigbee Device Details of a Tuya Zigbee device :   
![image](https://github.com/user-attachments/assets/a97d1238-03cb-4077-acad-7a20e7bdd919)  


As usual, Tuya has its interpretations of the Zigbee standards and has swapped the usual meaning of the 'model' and 'manufactuer'

**'Model'** - Tuya (mis)uses this field to keep something that they call '[Mode Id](https://developer.tuya.com/en/docs/iot-device-dev/tuya-endtocloud-logic?id=Kav5tfxsbsncf#title-7-Mode%20ID)'*, which can be interpreted as a device type.  Some commonly used 'models' are : 
* TS0001, TS0002, TS0003, TS0004 .... typically these are mains-powered N-gang switches (with neutral)
  * [Tuya Zigbee Multigang Switch](https://github.com/kkossev/hubitat-muxa-fork/blob/master/drivers/zemismart-zigbee-multigang-switch.groovy)
  * [Tuya Zigbee Fingerbot](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Zigbee%20Fingerbot)
  * [Tuya Zigbee Valve](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Zigbee%20Valve)
  * [Tuya Zigbe Metering Plug](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Zigbee%20Metering%20Plug)
* TS0011, TS0012, TS0013, TS0014 .... typically these are- mains-powered N-gang switches (without neutral)
  * [Tuya Zigbee Switch](https://github.com/kkossev/hubitat-muxa-fork/blob/master/drivers/zemismart-zigbee-multigang-switch.groovy)
* TS0041, TS0042, TS0043, TS0044 .... typically these are battery-powered N-gang scene switches (buttons)
  * [Tuya Zigbee Switch](https://github.com/kkossev/hubitat-muxa-fork/blob/master/drivers/zemismart-zigbee-multigang-switch.groovy)
* TS004F - typically is a button / scene switch (proprietary)
  * [Tuya Zigbee Scene Switch TS004F](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20TS004F)
  * [Tuya Zigbe Metering Plug](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Zigbee%20Metering%20Plug) (exception)
* TS011F - plugs/sockets
  * [Tuya Zigbe Metering Plug](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Zigbee%20Metering%20Plug)
  * [Tuya Zigbee Multigang Switch](https://github.com/kkossev/hubitat-muxa-fork/blob/master/drivers/zemismart-zigbee-multigang-switch.groovy)
  * [Tuya Zigbee Valve](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Zigbee%20Valve)
* TS0201 - [Tuya Zigbee Temperature Humidity Sensors](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Temperature%20Humidity%20Illuminance%20LCD%20Display%20with%20a%20Clock)
* TS0202 - PIR sensors
* TS0203 - Contact sensors
* TS0204 - Gas detectors
* TS0205 - Smoke detectors
* TS0207 - Water detectors
* TS0210 - Vibration sensors
* TS0222 - Luminance sensors
* TS130F - Curtain switch controllers
* TS0501B - Dimmable lights
* TS0502B - CT white lights
* TS0503B - Color lights
* TS0504B - CT + RGB lights
* TS0505B - white + RGB lights
* TS110E - Proprietary versatile dimmer switch
* TS0601 - (my favorite one) - could be anything! :) 
  * [Tuya Zigbee Valve](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Zigbee%20Valve)
  * [Tuya Zigbe Metering Plug](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Zigbee%20Metering%20Plug)
  * [Tuya Scene Switch](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20TS004F)
  * [Tuya Zigbee Thermostat](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Zigbee%20TRV)
  * [Tuya Zigbee Wall Thermostats (obsolete driver)](https://github.com/kkossev/Hubitat-Tuya-Wall-Thermostat)
  * [Tuya Zigbee TRV](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Zigbee%20TRV)
  * [Tuya Zigbee Smoke Detector](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya_Zigbee_Smoke_Detector)
  * [Tuya Zigbee mmWave Sensor](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Zigbee%20mmWave%20Sensor)
  * [Tuya Zigbee Motion Multi Sensor](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Multi%20Sensor%204%20In%201)
  * [Tuya Zigbee Contact Sensor](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Contact%20Sensor)
  * [Tuya Zigbee Tank Level Monitor](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Zigbee%20Tank%20Level%20Monitor)
  * [Tuya Zigbee Dimmer modules](https://github.com/kkossev/hubitat-matt-hammond-fork/blob/master/drivers/tuya-zigbee-dimmer-module.groovy)
  * [Tuya Zigbee Dimmer](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Zigbee%20Dimmer)
  * [Tuya Zigbee Button Dimmer](https://github.com/kkossev/Hubitat/blob/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20TS004F/Tuya%20Zigbee%20Button%20Dimmer.groovy)
  * [Tuya Zigbee Control Screen Panel](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Zigbee%20Control%20Screen%20Panel)
  * [Tuya Zigbee Light Sensor](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Zigbee%20Light%20Sensor)
  * [Tuya Zigbee Chlorine Meter](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Zigbee%20Chlorine%20Meter)
  * [Tuya Zigbee Water Leak Sensor](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20NEO%20Coolcam%20Zigbee%20Water%20Leak%20Sensor)
  * [Tuya Zigbee Valve](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Zigbee%20Valve)
  * [Tuya Zigbee Temperature Humidity Sensors](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Temperature%20Humidity%20Illuminance%20LCD%20Display%20with%20a%20Clock)
  * [Tuya Zigbee Switches](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Zigbee%20Switch)
  * [Tuya Zigbee Rain Sensor](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Zigbee%20Rain%20Sensor)
  * [Tuya Zigbee Siren](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Smart%20Siren%20Zigbee)
  * [Tuya Zigbee Garage Door Opener](https://github.com/kkossev/Hubitat/tree/fbec17fcb32195c9012c0f5127ad5eca4f773262/Drivers/Tuya%20Zigbee%20Garage%20Door%20Opener)
  * 




--------------

**IMPORTANT**: When asked to provide the Zigbee details for a Tuya device, please **do not post screenshots**, but use the PC mouse to select/copy and paste the needed data as text, not as a picture!

![image](https://github.com/user-attachments/assets/e98e3c29-65fd-42e4-aeb3-42d02da7739b)

Pasting the copied text in the Hubitat forum will look like this : 

> * endpointId: 01  
> * application: 65  
> * buttonCombos: 0<br>
> * driver: 2.0.1 2023/08/14 8:39 PM<br>
> * inClusters: 0003,0004,0005,0006,1000,0008,0300,EF00,0000<br>
> * manufacturer: _TZ3210_wxa85bwk<br>
> * model: TS0505B<br>
> * outClusters: 0019,000A<br>
> * physicalButtons: 0<br>
> * softwareBuild:<be>


***
## Frequently Asked Questions

Q: I have purchased this Tuya device from this site (link to the site). Do you think it will work with Hubitat?

A: It is impossible to tell whether a Tuya device will work in Hubitat based on the product picture or the seller's site. There are many different Tuya devices that look the same but have totally different firmware inside.

Q: I have identified my Tuya device Zigbee model and manufacturer. Do you know if it will work properly in Hubitat?
A: The only way to know is to install the proper driver and try it. When changing drivers, make sure you click on the Configure button (or select 'LOAD ALL DEFAULTS' and click the 'Initialize' button above.


Q: Will the Tuya devices stop working properly over time?

A: No, if the device is Zigbee and the right HE driver was identified, installed, and worked correctly. All Hubitat drivers new versions (both inbuilt/system and custom/community) are trying to be backward compatible.

A: Yes, if the Tuya device uses WiFi for communication - there is always a risk that Tuya may shut down the free 'developers' access to their Cloud services. Purchase and use only Zigbee Tuya devices when possible.


Q: My Tuya Zigbee device model is TS0601.  Which is the right TS0601 driver? Do I need to install only one driver?

A: Unfortunately, there is no single TS0601 driver in Hubutat. Tuya (mis)uses Zigbee model TS0601 for many and very different types of devices. See the detailed information above for TS0601 devices and find the correct driver, depending on the device type.


Q: What's wrong when posting screenshots?

A: The device model/manufacturer, the inClusters data, etc., are usually needed to search the web (or Hubitat forum) for information available for this particular device. The screenshot pixels are not searchable... It is difficult and prone to errors to read correctly and then type in the random letters and numbers that are used for the manufacturer value. So please help the developer with the difficulties reading the small random characters from the screenshot and select/copy/**paste the needed information as text**.


***


back to [How To:](https://github.com/kkossev/Hubitat/wiki/How%E2%80%90To)

back to [Wiki Home](https://github.com/kkossev/Hubitat/wiki) 

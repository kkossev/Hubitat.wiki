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
* 'Model' - Tuya (mis)uses this field to keep something that they call '[Mode Id](https://developer.tuya.com/en/docs/iot-device-dev/tuya-endtocloud-logic?id=Kav5tfxsbsncf#title-7-Mode%20ID)'*, which can be interpreted as a device type.  Some commonly used 'models' are 
  * TS0001, TS0002, TS0003, TS0004 .... - mains-powered N-gang switches (with neutral)
  * TS0011, TS0012, TS0013, TS0014 .... - mains-powered N-gang switches (without neutral)
  * TS0041, TS0042, TS0043, TS0044 .... - battery-powered N-gang scene switches (buttons)
  * TS004F - 4-gang scene switch (proprietary)
  * TS011F - plugs/sockets
  * TS0201 - Temperature and humidity sensors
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


Q: What's wrong when posting screenshots?

A: The device model/manufacturer, the inClusters data, etc., are usually needed to search the web (or Hubitat forum) for information available for this particular device. The screenshot pixels are not searchable... It is difficult and prone to errors to read correctly and then type in the random letters and numbers that are used for the manufacturer value. So please help the developer with the difficulties reading the small random characters from the screenshot and select/copy/**paste the needed information as text**.


***


back to [How To:](https://github.com/kkossev/Hubitat/wiki/How%E2%80%90To)

back to [Wiki Home](https://github.com/kkossev/Hubitat/wiki) 

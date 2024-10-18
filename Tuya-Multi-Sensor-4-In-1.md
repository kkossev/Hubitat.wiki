
# The mmWave sensors support is moved from this driver to a new dedicated driver : 

https://community.hubitat.com/t/alpha-tuya-zigbee-mmwave-sensors-moving-the-code-from-the-tuya-4-in-1-driver/137410


----------------------------------------

This driver can be installed from Hubitat Community Package Manager ([HPM](https://community.hubitat.com/t/release-hubitat-package-manager-hubitatcommunity/94471)). Search for "Tuya Zigbee Multi-Sensor 4 In 1" or tag "Zigbee"

If you have already installed the driver manually, please do a **Match search in HPM** and then check for any updates.

The driver can be installed manually from: https://raw.githubusercontent.com/kkossev/Hubitat/main/Drivers/Tuya%20Multi%20Sensor%204%20In%201/Tuya%20Multi%20Sensor%204%20In%201.groovy 

Most of Tuya Motion sensors should work out of the box using HE inbuilt "Generic Zigbee Motion Sensor (no temp)" driver. However, there are some non-standard Tuya motion sensors which never send 'Motion Inactive' events to HE, or have additional capabilities, or allow specific parameters configuration, or simply do not follow Zigbee ZHA 1.2 standards. 

If your Tuya device did not work with the HE inbuilt drivers, simply changing to this driver is usually not enough. You need to pair the device again to HE hub, at a close distance (less than 1-2 meters). This driver should be selected automatically during the Zigbee pairing procedure. If not, most probably you have a new device model or manufacturer - please post the device details in this thread. The model and the manufacturer can be found on the Device Details - "Data' section. Please try to select. copy and paste these values as a text, not as a picture.


## Supported Passive InfraRed (PIR) sensors :

|  Device | Features| Links |
|---|---|---|
|  **Tuya ZigBee Multi-Sensor 4 in 1** <br> ![image](https://user-images.githubusercontent.com/6189950/163685629-86881a7a-0e3e-4b86-b568-16a3ff8c8fcd.png) |Zigbee ID: _TZ3210_zmy9hjay, _TYST11_i5j6ifxj, _TYST11_7hfcudw5<br><br>Price Range: Mid <br><br>Reports: Motion, Illuminance, Temperature, Humidity<br>Configuration: sensitivity, Keep Time, LED | AliExpress: [link](https://s.click.aliexpress.com/e/_DD2I7Ox)|
| | | |
| **Tuya ZigBee Multi-Sensor 3 in 1** <br> ![image](https://user-images.githubusercontent.com/6189950/163686024-e1de1fed-8c03-4729-a359-607654780992.png) | <br> Price range: Mid<br><br>Reports: Motion, Temperature, Humidity<br>Configuration:Sensitivity, Keep Time | AliExpress: [link](https://s.click.aliexpress.com/e/_DeNBxEF)<br>AliExpress: [link](https://s.click.aliexpress.com/e/_DD1Eamf)<br>|
| | | |
| **Tuya ZigBee Multi-Sensor 2 in 1** <br> ![image](https://user-images.githubusercontent.com/6189950/206842638-dc591556-74f6-44b3-8b01-060b644f30df.png) | model: TS0601<br>Manufactuer: TZE200_3towulqd <br>Battery: 2450<br>Reports: motion and illuminance<br>Configuration: sensitivity and rettrigger time (10/30/60/120)| <br> AliExpress: [link1](https://s.click.aliexpress.com/e/_DExiZcR)<br> AliExpress: [link2](https://s.click.aliexpress.com/e/_DEK0ptD)<br>AliExpress: [link3](https://s.click.aliexpress.com/e/_DEYbM1V) <br>AliExpress: [link4](https://s.click.aliexpress.com/e/_De3sEkL)<br>AliExpress: [link5](https://s.click.aliexpress.com/e/_DDP1AAJ)<br>| 
| | | |
| **TUYATEC RH3040 Motion Sensor** <br>![image](https://user-images.githubusercontent.com/6189950/155217683-4714c07e-939e-4c74-9ba5-fc59ccef98b1.png) | Reports: Motion, Battery<br> | <br>AliExpress: [link](https://s.click.aliexpress.com/e/_DFTUsrv )<br> AliExpress: [link](https://s.click.aliexpress.com/e/_DmXDeLp) <br>AliExpress: [link](https://s.click.aliexpress.com/e/_DmXDeLp)<br> AliExpress: [link](https://s.click.aliexpress.com/e/_Dl6imHN)<br>AliExpress: [link](https://s.click.aliexpress.com/e/_DmAbd2T)<br><br>Review:[(link)](https://investio.pro/zemismart-tuya-motion-sensor-for-smart-home-connection-to-home-assistant/) |
| | | |
|  **PIR Motion Sensor** <br> ![image](https://user-images.githubusercontent.com/6189950/155220379-41c88ccf-1d9a-4c7c-b00a-cc5a67d69cb1.png) | Reports: Motion, Battery<br><br> | AliExpress: [link1](https://s.click.aliexpress.com/e/_DEP1kkL)<br>AliExpress:  [link2](https://s.click.aliexpress.com/e/_Debje6R)<br>AliExpress:  [link3](https://s.click.aliexpress.com/e/_DmZLfsr) <br> |
| | | |
|**Tuya ZigBee PIR Motion Sensor** <br> ![image](https://user-images.githubusercontent.com/6189950/180646422-4db28a30-a67f-4eb9-a076-bad21951691b.png) | Reports: Motion, Battery<br><br> Zigbee ID: TS0202  _TZ3000_bsvqrxru <br> | AliExpress: [link](https://s.click.aliexpress.com/e/_DFEi7cB)<br>AliExpress: [link](https://s.click.aliexpress.com/e/_DDl6a2r)<br> |
| | | |
|  **PIR sensor TS0202** <br>![image](https://user-images.githubusercontent.com/6189950/154433141-af9f57a4-0aad-4405-bcbd-1155da268a06.png) | Reports: Motion, Battery<br> | <br>AliExpress: [link](https://s.click.aliexpress.com/e/_DmoJc0T)<br>AliExpress: [link](https://s.click.aliexpress.com/e/_DcJS3BN)<br>AliExpress: [link](https://s.click.aliexpress.com/e/_DDRdMYj)<br>AliExpress: [link](https://s.click.aliexpress.com/e/_Dd6lDHZ)<br>AliExpress: [link](https://s.click.aliexpress.com/e/_DBx8gOB) <br> |
| | | |
| **Tuya  Ceiling-mounted Human Presence Sensor AIR** <br>![image](https://user-images.githubusercontent.com/6189950/167108614-63b33209-50a4-49fa-b185-32c375e92e10.png) | Zigbee ID: "TS0601"; "__TZE200_auin8mzr" <br><br>Price range: mid  <br>Driver status: fully operational<br>  | AliExpress: [(link)](https://s.click.aliexpress.com/e/_Dk2id9p) <br>|
| | | |
| **PIR Motion Sensor Detector With Light Sensor Scene Switch** <br> ![image](https://github.com/kkossev/Hubitat/assets/6189950/386c4047-5dd0-44d7-9fca-0d6eea98bbaf)| Model : TS0202 <br>Manufacturer : _TZ3210_cwamkvua <br><br> | AliExpres: [link](https://s.click.aliexpress.com/e/_DBt1Guj)<br>AliExpress: [link](https://s.click.aliexpress.com/e/_DDELb39)<br>|
| | | |

----------------------------

## Compatibility

* Tuya specific cluster 0xEF00 PIR sensors
Note: currently, the driver is tested only with :
  *  model:"TS0202" PIR sensors
  *  model:"TS0601" PIR sensors
  * model: "TS0601" Microwave Radars
* IAS cluster 0x0500 sensors
  *  model:"TS0202" - various manufacturers
  * model:"RH3040" - various manufacturers
* Tuya new millimeter wave  radars Human Presence sensor support
-----------------------------------
## Features

* Motion detection
* Temperature
* Humidity
* Illuminance (4in1 models )
* Battery reporting (for most of the models)
* Tamper Alert (4in1 and 3in1 only)
* Reset Motion to Inactive software timer
* PIR sensor sensitivity configuration (for some models)
* Keep Time configuration (for some models)
* New Tuya radars 'Human Presence' support and specific configurations
------------------
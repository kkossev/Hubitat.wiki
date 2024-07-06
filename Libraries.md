_last edited 2024-07-06_

This is a list of Groovy libraries that I use in most of my new drivers. 
These libraries are work-in-progress, so at the current stage I do not recommend to be used as library files by other HE community developers, as there are often breaking changes.

In the published drivers, the used libraries code is included explicitly in the single driver code, thus ensuring that if it works on my hub, will work on the other users hubs as well .. :) 

There are two typical custom driver compositions:
* customDriver code that includes commonLib and specific clusters libraries - used for single device drivers. The device-specific Zigbee messages are handled in the custom cluster handlers, which are defined in the custom driver code.
* customDriver code that includes commonLib + deviceProfileLib and specific clusters libraries - used for multi-profile device drivers. The device-specific Zigbee messages are handled in the deviceProfileLib, as defined in the DeviceProfileV3 static map.

------------------

# commonLib.groovy 

Every custom driver must obligatorily include the commonLib. It defines resources used by all devices, handles the standard ZCL messages, and performs basic Tuya 0xEF00 cluster processing.

* Capabilities : 
  * 'Configuration'
  * 'Refresh'
  * 'Health Check'
  * 'Power Source'.
* Attributes : 
  * 'healthStatus'
  * 'rtt'
  * 'Status'
* Commands : 
  * 'configure'
* Preferences : 
  * 'advancedOptions'
  * 'healthCheckMethod'
  * 'healthCheckInterval'
  * 'traceEnable'

### commonLib public methods

#### parse() 

#### clearIsDigital()

#### intTo16bitUnsignedHex()

#### intTo8bitUnsignedHex()

#### standardParseTuyaCluster()

#### standardProcessTuyaDP()

#### getTuyaCommand() and sendTuyaCommand() : 

#### tuyaTest()

#### tuyaBlackMagic()

#### aqaraBlackMagic() 

#### initializeDevice()
If there is a customInitializeDevice() method defined in the custom driver, it returns the list of the specific device initialization Zigbee commands.

#### configureDevice()
If there is a customConfigureDevice() method defined in the custom driver, it returns the list of the specific device configuration Zigbee commands.

#### refresh()
If there is a customRefresh() method defined, it executes the Zigbee commands returned from the custom driver. Otherwise, calls all known refresh methods from the libraries, if included - onOffRefresh, groupsRefresh, batteryRefresh, levelRefresh, temperatureRefresh, humidityRefresh, illuminanceRefresh. TODO - check all libraries!

#### setRefreshRequest()

#### clearRefreshRequest()

### clearInfoEvent()

#### sendInfoEvent()

#### ping()

#### sendRttEvent()

#### scheduleCommandTimeoutCheck() - TODO

#### updated()
Invoked by Hubitat when the driver configuration is updated. Checks the driver version; unscheduled all periodic jobs; reschedules logsOff and traceOff; schedules the DeviceHealthCheck; at the end invokes **customUpdated**().

#### configure(String command) 
Invokes one of the ConfigureOpts functions (TODO)

#### configure()
Invokes tuyaBlackMagic() or aqaraBlackMagic() commands; calls initializeDevice(); calls configureDevice()

#### loadAllDefaults()

#### installed()
Invoked when the device is installed with this driver automatically selected. Sends 'unknown' values for healthStatus and powerSource attributes, then schedules calling 'updated' and 'queryPowerSource'.

#### initialize()
Invoked from 'LoadAllDefaults'. Initializes all common variables and updates Tuya/Aqara versions.

#### safeToInt(), safeToDouble(), safeToBigDecimal()

#### sendZigbeeCommands()
TODO!




-----------------

# deviceProfileLib.groovy

-----------------

# batteryLib.groovy

-----------------

# buttonLib.groovy


--------------


# energyLib.groovy


---------


# groupsLib.groovy


------------

# humidityLib.groovy

---------------

# illuminanceLib.groovy

-----------------


# levelLib.groovy

-------------

# rgbLib.groovy

--------------

# temperatureLib.groovy

----------------

# xiaomiLib.groovy


----------------
back to https://github.com/kkossev/Hubitat/wiki


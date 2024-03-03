
_last updated 03/03/2024_

## Known Matter Advanced Bridge driver issues

* Performance may not be the optimal, because of the huge state variables. Optimizating the speed/performance will be a second stage of the project, after the BETA release.
* TODO
-----------------------------

## Known Hubitat Matter platform limitations and issues : 

* initialize() method is called on every Matter error - resulting in multiple subscriptions to one and the same attribute.
* unsubscribe() resets all Matter connections - results in re-subscribing all other Matter devices connected to the same HE hub
* Hubitat is not notified when a Matter device has been reset (powered off/on) - the subscriptions (automatic reporting) are lost!
* Matter interface status (operational/failure) can not be checked by the driver - it is unknown whether the bridge is online or offline before sending a ping command.
* Subscription to Matter events does not work - this prevents buttons/scene switches supprot in Hubitat. 
* There is no decoding of the Maatter complex data structures - Hue bridge rooms as example can not be imported.
* Hubitat parser for some matter messages throws exception java.lang.ArrayIndexOutOfBoundsException - the effect of this problem is unknown.


----------------------------

([back to Matter Advanced Bridge main page](https://github.com/kkossev/Hubitat/wiki/Matter-Advanced-Bridge))
If you have manually installed a custom driver for HE, it is a good practice to use the Hubitat Package Manager (HPM) to receive automatic updates on the driver.

For those who have already installed it manually, please try to use the HPM "**MatchUp**" function first.

If 'Match Up' does not work for some reason (it sometimes happens in my environment), you may end up with two drivers named the same (I will use my "Zigbee Button Dimmer" driver in the examples below).

First, find the devices that are using this driver by filtering for 'Zigbee Button Dimmer' (replace the search text with your problematic driver name)
![image](https://github.com/kkossev/Hubitat/assets/6189950/4301a4be-d076-4067-9a5c-5fd37d30b071)


Then, for each device, manually change the devices that use the old driver to the new one installed via HPM and then delete the old one.
![image](https://github.com/kkossev/Hubitat/assets/6189950/72237dfe-582d-492e-b0f1-0b6b99bc3ea7)


Finally, delete the old driver : ( it has an older 'Last Modified' time stamp) : 
![image](https://github.com/kkossev/Hubitat/assets/6189950/2e4a8f44-e4ac-46f3-8e1f-1e1e84eadbb1)

---------------

back to [How To](https://github.com/kkossev/Hubitat/wiki/How%E2%80%90To#-how-to-delete-duplicated-drivers)

back to [Wiki Home](https://github.com/kkossev/Hubitat/wiki) 
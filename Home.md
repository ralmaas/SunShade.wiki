# SunShade project
## # Introduction
Bought the Geekcreit 2-channel relay from Banggood because it had:
* Support in Tasmota
* Two independent relays, both  with NO, NC and CO available
* Built-in power-supply
The motor for the Sun-shade is running on 220V and has one common terminal and one terminal for UP and one for DOWN.
The connection of the Geekcreit will be as this:
![patching](https://github.com/ralmaas/SunShade/blob/master/power-attachment.png)
The top left relay will determine the direction and the bottom left relay will complete the circuit.
The unit will have three buttons on the front:
* UP
* STOP and
* DOWN
## Programming
The Tx/Rx used for uploading the Tasmota code has to be soldered to the ESP8285 chip on the pins indicated above. Gnd and 3.3V will also be hooked up from the FTDI interface.
Downloaded the Tasmota source code (version 6.6.0), compiled and uploaded.
After the initial setup to local WiFi the Tasmota is configured for the module:
![Tasmota-configuration](https://github.com/ralmaas/SunShade/blob/master/tasmota-config.png)
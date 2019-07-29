# SunShade project
## Warning !!!
**A warning is required:**
If the housing is removed on the Geekcreit Dual-channel unit please pay utmost attention to the capacitor on the power-supply board. Long leads are in the open on the rectifier capacitor measuring above **310 Volt** !!!!

![Warning](https://github.com/ralmaas/SunShade/blob/master/pictures/warning.png) 

## # Introduction
Bought the Geekcreit 2-channel relay from Banggood because it had:
* Support in Tasmota
* Two independent relays, both  with NO, NC and CO available
* Built-in power-supply
The motor for the Sun-shade is running on 220V and has one common terminal and one terminal for UP and one for DOWN.
The connection of the Geekcreit will be as this:
![patching](https://github.com/ralmaas/SunShade/blob/master/pictures/power-attachment.png)

The top left relay will determine the direction and the bottom left relay will complete the circuit.
The unit will have three buttons on the front:
* UP
* STOP and
* DOWN
## Programming
The Tx/Rx used for uploading the Tasmota code has to be soldered to the ESP8285 chip on the pins indicated above. Gnd and 3.3V will also be hooked up from the FTDI interface to the two topmost ports on the six-pin connector.

Downloaded the Tasmota source code (version 6.6.0), compiled and uploaded.

After the initial setup to local WiFi the Tasmota is configured for the module:
![Tasmota-configuration](https://github.com/ralmaas/SunShade/blob/master/pictures/tasmota-config.png)

Configured as “Generic (18)” and then a command line command to get the GPIO10 (Setoption51 on) 

And finally setting the MQTT-server.

Note: Since GPIO10 is available on the 6-pin header it will be used for the STOP-button. (GPIO0 will be UP and GPIO9 will be DOWN).

The initial testing went OK, but there is one problem; **button #3**.

As mentioned in the Tasmota-Wiki this button is connected to an unidentified chip that causes different behaviors of the board. You may have to step through different “operation modes” before the unit is under normal control.

The good thing is that once this mode is found it SEEMS to “survive” a power down/up.

But for the unit to be placed in normal operation I would like to be sure of the behavior of the unit.

Hence:
## HW modification
After looking at the references shown at the end of this document and the circuit board traces, I ended up with this schematics of the board:
![Schematics](https://github.com/ralmaas/SunShade/blob/master/pictures/geekcreit-schematics.png)

The unknown chip was removed and a couple of wires applied as follows:
![patch](https://github.com/ralmaas/SunShade/blob/master/pictures/patch-on-unknown-chip.png)

Result:
![Soldered patch](https://github.com/ralmaas/SunShade/blob/master/pictures/solder-patch.png)

This makes the ESP8285 controlling the relay-drivers **directly**.
## Home Assistant
Testing the unit with these yaml-settings:
sensor/sunshade.yaml:
```
- platform: mqtt
  name: "SONOFF_SUN_Info1"
  unit_of_measurement: ""
  state_topic: "tele/SONOFF_SUN/INFO1"
- platform: mqtt
  name: "SONOFF_SUN_Info2"
  unit_of_measurement: ""
  state_topic: "tele/SONOFF_SUN/INFO2"
- platform: mqtt
  name: "SONOFF_SUN_Info3"
  unit_of_measurement: ""
  state_topic: "tele/SONOFF_SUN/INFO3"
```

switch/sunshade.yaml:
```
- platform: mqtt
  name: "SONOFF_SUN_uptime"
  unit_of_measurement: ""
  state_topic: "status/SONOFF_SUN/Uptime"
- platform: mqtt
  name: "SONOFF_SUN_RSSI"
  unit_of_measurement: "dB"
  state_topic: "status/SONOFF_SUN/RSSI"
- platform: mqtt
  name: "SONOFF_SUN_BSSId"
  unit_of_measurement: ""
  state_topic: "status/SONOFF_SUN/BSSId"

- platform: mqtt
  name: "SONOFF_SUN_Info1"
  unit_of_measurement: ""
  state_topic: "tele/SONOFF_SUN/INFO1"
- platform: mqtt
  name: "SONOFF_SUN_Info2"
  unit_of_measurement: ""
  state_topic: "tele/SONOFF_SUN/INFO2"
- platform: mqtt
  name: "SONOFF_SUN_Info3"
  unit_of_measurement: ""
  state_topic: "tele/SONOFF_SUN/INFO3"
```
## Node-RED to the rescue
When testing I get a log-message in HASS: The tele/SONOFF_SUN/STATE string returned is "too long". HASS have a maximum of 255 characters of an MQTT-string!
OK: Setting up a small flow in Node-RED to extract the interesting parts of the STATE; Uptime, RSSI and BSSId

![NR-flow](https://github.com/ralmaas/SunShade/blob/master/pictures/node-red-flow.png)

And I get this in HASS GUI:

![HA](https://github.com/ralmaas/SunShade/blob/master/pictures/HA-demo-1.png)
## Automation
The finished unit have got two buttons on the front:
* DOWN / STOP and
* UP

Initial state is both relays are in OFF-state.
Pressing button DOWN/STOP will engage relay #1, and since relay #2 is disengaged the curtain will go down.
After 25 seconds the relay will be disengaged.

Pressing button DOWN/STOP will engage relay #1, and since relay #2 is disengaged the curtain will go down.
After 25 seconds the relay will be disengaged.

Pressing button UP will engage relay #2 and the automation will also engage relay #1. The curtain will go up.
After 25 seconds the relays will be disengaged.

Pressing the DOWN/STOP button while the motor is running will cause it to stop (relay #1 is disengaged)
After 25 seconds the automation will disengage both relays.

## References
[Banggood site](https://www.banggood.com/Geekcreit-2-Channel-AC-85V-250V-APP-Remote-Control-WIFI-Wireless-Switch-Socket-For-Smart-Home-p-1114958.html)

[ESP8285 datasheet](https://datasheet.lcsc.com/szlcsc/Coolkit-PSF-B04-GL_C168937.pdf)

[Tasmota setup](https://github.com/arendst/Sonoff-Tasmota/wiki/Geekcreit-Sonoff-2-Channel-Relay-(AC-85V-250V))

[Discussion on support](https://github.com/arendst/Sonoff-Tasmota/issues/1970)
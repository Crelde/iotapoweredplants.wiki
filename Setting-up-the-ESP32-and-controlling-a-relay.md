# Introduction
This part of the project enables you to switch on/off a water pump, by connecting it to a esp32 board with a relay! Here you can see what you need, how you set it up and finally how to flash the ESP32 to run the code.
## Parts
* 1x [ESP32 Development board](https://minielektro.dk/esp32-udviklingskort-med-wifi-bluetooth.html)
* 1x [Single Channel Relay Module](https://www.banggood.com/1-Channel-5V-Relay-Control-Module-Low-Level-Trigger-Optocoupler-Isolation-p-1556669.html)
* 1x [Submersible Water Pump](https://www.amazon.com/Priming-Water-Cooled-Cooling-Circulation-Interface/dp/B07FMR73ZF)
* 1meter of PVC tube 5/16
* Jumper Wires

## ESP32 Schematic
<img src="https://i.imgur.com/xIdlcih.png)" width="350"></img>

## Setting up the hardware
In the schematic you can see the ESP32 board, the grey wire is connected to GPIO27 which is setup to be Relay 1 in the ESP32 code.

For this setup it might have been more correct to use a transistor instead of a relay, but in a larger scale setup where the pump is powered from an external data source a relay would make more sense.

The Out part of the relay gets power from the ESP32 through the power channel on the breadboard and is then connected to the power wire of the pump. The ground wire on the pump is connected to the GND channel.

The pump initially had a USB interface, which I cut off in order to put the wires directly onto the breadboard!

Here is a [link](https://www.amazon.com/Priming-Water-Cooled-Cooling-Circulation-Interface/dp/B07FMR73ZF) to the pump that I used. If you cut off the usb head you get a red (power) and a black (gnd) wire that you can connect to the breadboard.

## Flashing your ESP32 to run the project

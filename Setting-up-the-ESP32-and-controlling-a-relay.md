# Introduction

## ESP32 Schematic
<img src="https://i.imgur.com/xIdlcih.png)" width="350"></img>

In the schematic you can see the ESP32 board, the grey wire is connected to GPIO27 which is setup to be Relay 1 in the ESP32 code.

For this setup it might have been more correct to use a transistor instead of a relay, but in a larger scale setup where the pump is powered from an external data source a relay would make more sense.

The Out part of the relay gets power from the ESP32 through the power channel on the breadboard and is then connected to the power wire of the pump. The ground wire on the pump is connected to the GND channel.

The pump initially had a USB interface, which I cut off in order to put the wires directly onto the breadboard!

Here is a [link](https://www.amazon.com/Priming-Water-Cooled-Cooling-Circulation-Interface/dp/B07FMR73ZF) to the pump that I used. If you cut off the usb head you get a red (power) and a black (gnd) wire that you can connect to the breadboard.
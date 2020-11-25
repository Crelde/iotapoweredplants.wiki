On this page you can learn how to extend the Bosch XDK110 to use analog sensors and how to send this data to the tangle using Keepy.

The Bosch XDK is a nifty device that packs a bunch of sensors into a small package and make it easy to start prototyping. It comes with an [extension bus](https://alfredo-reyes-montero.gitbook.io/iot-bosch/devices/bosch-xdk-110/xdk-extension-bus) that allows you to connect a breadboard and add more sensors.

## Parts
* 1x [XDK 110](https://developer.bosch.com/web/xdk/buy)
* 1x [Soil Sensor](https://www.banggood.com/20Pcs-Soil-Hygrometer-Humidity-Detection-Module-Moisture-Sensor-p-1023059.html)
* Jumper Wires

## Setting up the hardware

### XDK110 Schematic
I wasn't able to find any Fritzing components for the XDK Extension Bus. So I added an Arduino to show how to wire the sensor. Instead of connecting to the A0 on the Arduino, you should connect it to an ADC pin on the Extension Bus for example the PD5 pin.

</br>
<img src="https://i.imgur.com/5STSVZW.png" width="300">
<img src="https://s3.eu-central-1.amazonaws.com/knowlegebase-images/000_misc/000_technical_information/fig2.png" width="300">
</br>


### My setup
</br>
<img src="https://i.imgur.com/zAiXOzh.jpg" width="300">
</br>

## Flashing the XDK110
Start by setting up the [XDK Workbench](https://developer.bosch.com/web/xdk/downloads) in order to work with the device.

If you cloned my project you should have a folder named **"XDK110_IotaPlantSensor"**

The first thing to do is go to the **source** folder and open the **IotaPlants.h** file. Here you have to edit the definitions to connect to your own wifi and give the XDK110 a device name and finally point it to your [Keepy installation](https://github.com/Crelde/iotapoweredplants/wiki/Getting-started-with-Keepy-Visualizations), you can also choose to use the original Keepy project from iot2tangle, but then you won't have the visualizations! :)

Now you should be able to flash the xdk, by building the project and clicking the flash button.

But if you want to add more sensor datapoints, for example from analog sensors, you need to edit the IotaPlants.c file.

To be able to gather data from analog sensors we need to use the Analog to Digital Converter (ADC).

The XDK110 has two ADC pins (PD5 and PD6) so you have to use one of those. Check [this link](https://developer.bosch.com/web/xdk/technical-information) for more technical information on the XDK110.

In my case I have added an analog moisture sensor, so what we want to do here is measure the resistance. Because it has a proportional value to the moisture in the soil! You can read more about how the sensor works [here](https://lastminuteengineers.com/soil-moisture-sensor-arduino-tutorial)
![](https://lastminuteengineers.com/wp-content/uploads/arduino/Soil-Moisture-Sensor-Working.gif)

Now we need two files in the sensors folder, here I have added **External.c**.

It has an init function where I configure the ADC pin (PD5) as an input with a pull-down resistor.

Then we have the **processExternalData** that does the bulk of the work and reports the value back when called. You can read more about how the ADC works on the XDK 110 [here](https://developer.bosch.com/web/xdk/analog-to-digital-converter).

We also add an **External.h** file to the protected folder, to be able to import it.

Now that we have our new sensor functionality created, we need to use it in the **IotaPlants.C** file!

First I add the include to our header file:
```C
#include "External.h"
```
Then I add an entry to the typesSensors array in the beginning of the file: 
```C
bool typesSensors[8] = {
						true, //ENVIRONMENTAL
						true, //ACCELEROMETER
						true, //GYROSCOPE
						true, //INERTIAL
						true, //LIGHT
						true, //MAGNETOMETER
						true,  //ACOUSTIC
						true, //EXTERNAL
					};
```
As you can see I have already added the External data point, but if you want to add multiple sensors you have to create one for each datapoint you add.

This is also where you can disable the sensors that are already working out of the box on the XDK110.

Next find the **appInitSystem** function and add a case for our init function for our new sensor:
```C
    int i=0;
	for(i=0;i<MAX_SENSORS_ARRAY;i++){
		if(typesSensors[i]){
			switch(i)
		    {
				case ENVIRONMENTAL:
					environmentalSensorInit();
					break;
				case ACCELEROMETER:
					accelerometerSensorInit();
					break;
				case GYROSCOPE:
					gyroscopeSensorInit();
					break;
				case INERTIAL:
					inertialSensorInit();
					break;
				case LIGHT:
					lightsensorInit();
					break;
				case MAGNETOMETER:
					magnetometerSensorInit();
					break;
				case ACOUSTIC:
					acousticSensorInit();
					break;
				case EXTERNAL:
					externalSensorInit();
					break;
		    }
		}
	}
```
Last thing in the **IotaPlants.C** file is that we have to add code to actually get the reading, this is in the switch inside the **receiveBufferFromSensors** function:
```C
		switch(i)
		    {
				case ENVIRONMENTAL:
					aux = processEnvSensorData(null,0);
					break;
				case ACCELEROMETER:
					aux = processAccelData(null,0);
					break;
				case GYROSCOPE:
					aux = processGyroData(null,0);
					break;
				case INERTIAL:
					aux = processInertiaSensor(null,0);
					break;
				case LIGHT:
					aux = processLightSensorData(null,0);
					break;
				case MAGNETOMETER:
					aux = processMagnetometerData(null,0);
					break;
				case ACOUSTIC:
					aux = processAcousticData(null,0);
					break;
				case EXTERNAL:
					aux = processExternalData(null,0);
					break;
		    }
```

The final thing to be able to build the project is that we must expand the Makefile to include the **BSP_BoardShared.h** interface. We must also add the **External.c** as seen below.
```makefile
#List all the application header file under variable BCDS_XDK_INCLUDES in a similar pattern as below
export BCDS_XDK_INCLUDES = \
		-I$(BCDS_APP_SOURCE_DIR_SENSORS)/protected \
		-I$(BCDS_BASE_DIR)/xdk110/Platform/BSP/source \

export BCDS_XDK_APP_SOURCE_FILES = \
	$(BCDS_APP_SOURCE_DIR)/Main.c \
	$(BCDS_APP_SOURCE_DIR)/IotaPlants.c \
	$(BCDS_APP_SOURCE_DIR_SENSORS)/EnvironmentalSensor.c \
	$(BCDS_APP_SOURCE_DIR_SENSORS)/Accelerometer.c \
	$(BCDS_APP_SOURCE_DIR_SENSORS)/Gyroscope.c \
	$(BCDS_APP_SOURCE_DIR_SENSORS)/InertialSensor.c \
	$(BCDS_APP_SOURCE_DIR_SENSORS)/LightSensor.c \
	$(BCDS_APP_SOURCE_DIR_SENSORS)/Magnetometer.c \
	$(BCDS_APP_SOURCE_DIR_SENSORS)/Acoustic.c \
	$(BCDS_APP_SOURCE_DIR_SENSORS)/External.c \

```
Now you should be ready to build and flash the XDK and you should start seeing data come into Keepy, if you have set that part up!
## Next steps
[Learn to set up an ESP32 to listen to these values we have just setup and control a relay](https://github.com/Crelde/iotapoweredplants/wiki/Setting-up-the-ESP32-and-controlling-a-relay)!
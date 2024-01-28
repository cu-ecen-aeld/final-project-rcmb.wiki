# Overview

The objective of this project is to create a simple monitoring solution tailored for vertical industrial fermentation tanks. These tanks find applications in various industries such as dairy, pharmaceuticals, alcoholic beverages, and sewage treatment. Industrial fermentation, akin to an upscaled version of household bread making with yeast, relies on microorganisms, carbon, nitrogen, oxygen, and energy to transform source materials into the final product. The substantial size of industrial fermentation tanks facilitates the fermentation of large quantities of source materials, leading to increased production yield and improved production economics.

Ensuring optimal conditions for continuous fermentation is crucial. Parameters such as material temperature, tank pressure, and material level within the tank must be monitored to prompt actions like heating, cooling, venting, or pressure release.

This project employs a float-based design. A float, tethered to a food-grade flexible steel tube, is introduced into the tank. This setup allows the float to rise or sink based on the fluid (sludge) within the tank. The float houses sensor electronics and communicates with the external environment via an Ethernet cable inserted within the tube. The float is sealed to prevent seepage into the electronics.

The monitoring system is constructed using a Raspberry Pi Single Board Computer (SBC) and a sensor hat. Power can be supplied through Power over Ethernet (PoE) or via an insulated DC power cable inserted into the steel tube. Positioning the computing component of the monitor close to the sensors enables real-time compensation and calculations within the monitored environment. A remote monitoring station can then provide actionable metrics or trigger a response system.

[[/images/deploy.png|ALT TEXT]]

# Target Build System

This project uses Buildroot to generate the target OS.

# Hardware Platform

[[/images/block.png|ALT TEXT]]

Compute for this project is provided by a [Raspberry Pi 2 Model B](https://www.raspberrypi.com/products/raspberry-pi-2-model-b/). This device is powered by a BCM2836 and provides 1GB of onboard RAM. 

Pressure and temperature sensing is made using a NXP [MPL3115A2](https://www.nxp.com/products/sensors/pressure-sensors/barometric-pressure-15-to-150-kpa/absolute-digital-pressure-sensor-20-to-110-kpa:MPL3115A2) sensor. The [MPL3115A2](https://www.nxp.com/docs/en/data-sheet/MPL3115A2.pdf) is a compact, piezoresistive, absolute pressure sensor with an I2C digital interface. MPL3115A2 has a wide operating range of 20 kPa to 110 kPa, a range that covers all surface elevations on earth. The MEMS is temperature compensated utilizing an on-chip temperature sensor. The pressure and temperature data is fed into
a high resolution ADC to provide fully compensated and digitized outputs for pressure
in Pascals and temperature in °C. The compensated pressure output can then be
converted to altitude.

The pressure and temperature range of the device makes it apt for a variety of fermentation applications.

A [Xtrinsic Sense Board](https://www.farnell.com/datasheets/1804142.pdf) board is used for rapid development. The sensor board comes equipped with three of NXP (Freescale's)  XTRINSIC MEMS sensors. The MPL3115 is designed for accurate measurement of temperature and pressure, the MAG3110 for detection of magnetic fields, and the MMA8491 for measurement of physical positions. 

The sense board plugs on to the Raspberry Pi 2, making it easy to bring up the prototype. Production builds will require a custom PCB to be created.

# Open Source Projects Used

The original drivers provided by the board manufacturer does not work well and is dependent on the bcm2835 library and breaks the GPL license. Instead the below open source driver was used as a reference for development. 

* [rpi-mems-sensor](https://github.com/larsch/rpi-mems-sensor)

Additionally the C library provided by Sparkfun for the MPL3115A2 was used as a reference.

* [SparkFunMPL3115A2.cpp](https://github.com/sparkfun/MPL3115A2_Breakout/blob/V_H1.1_L1.2.0/Libraries/Arduino/src/SparkFunMPL3115A2.cpp)

Library to format JSON messages

* [cJSON](https://github.com/DaveGamble/cJSON/blob/master/cJSON.c)
# Previously Discussed Content

* Custom embedded Linux image creation using Buildroot for a Qemu target
* Device driver creation and loading
* Buildroot as a Git submodule
* Buildroot out of tree build

# New Content

* Using Buildroot to build an Linux image for physical hardware target
* Interfacing to a sensor using the i2c bus
* Updating the boot config.txt as part of the Buildroot build

# Shared Material

Scripts from the Buildroot assignment used after modification

* build.sh
* shared.sh
* save-config.sh
* clean.sh

# Source Code Organization

* [Buildroot base](https://github.com/cu-ecen-aeld/final-project-rcmb)
* [Sensor driver](https://github.com/cu-ecen-aeld/final-project-rcmb)

# Schedule Page
Link to the [Schedule Page](https://github.com/users/rcmb/projects/1/views/1)
# Overview

The goal of this project is to design a simple monitoring solution for vertical industrial fermentation tanks. Industrial fermentation tanks have applications in diary, pharmaceutical, alcoholic beverages, sewage treatment and several other industries. Industrial fermentation can be explained as  a scaled out model of household bread making with yeast. Fermentation involves microorganisms, carbon, nitrogen, oxygen and energy to ferment the source material into the final product. Industrial fermentation tanks are large to allow large quantities of the source material to be fermented resulting in increased yield and in turn the economics of production.

It is important that the fermentation conditions are ideal for continuous fermentation. Parameters like the temperature of the material, pressure within the tank and rise of material within the tank need to be monitored for action to heat, cool, vent or release pressure.

This project uses a float based design. The float will be introduced into the tank and tethered to a food grade flexible steel tube. This arrangement will allow the float to rise or sink based on the fluid (sludge) within the tank. The float will hold the sensor electronics and communicate to the external world over an Ethernet cable that is inserted within the tube. The float will be sealed to prevent seepage into the electronics. 

The monitor will be built using a Raspberry Pi SBC and a sensor hat. Power can be supplied either through PoE or via an insulated DC power cable inserted into the steel tube. Placing the monitor compute at the site of the sensors will allow any compensation and calculation to be performed closer to the monitored environment. A remote monitoring station can provide actionable metrics or trigger a response system.

[[/images/deploy.png|ALT TEXT]]
[[/images/block.png|ALT TEXT]]

# Target Build System
# Hardware Platform
# Open Source Projects Used
# Previously Discussed Content
# New Content
# Shared Material
# Source Code Organization
# Schedule Page
Link to the [Schedule Page](https://github.com/users/rcmb/projects/1/views/1)
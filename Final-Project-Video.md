# Overview
This page provides and overview of the AESD final project.

# Video Outline
See https://www.youtube.com/watch?v=zrlXwkhglBE

The video covers:
- Introduction
- Hardware implementation
- Working demonstration
- Visualization ideas

# Challenges
My most difficult challenge when implementing this project were:

- Working with a headless implementation as the connector to the HDMI was blocked
- Burn our of the serial module (forcing me to use Open SSH)
- Ordering the scripts within init.d to ensure that I2C loads before the application, spent a lot of time figuring out why the I2C reads were failing.
- Tried to use a different sensor and missed the use of the enable (EN) pin

# Lessons Learned

- Implementing a custom Linux image on hardware (Buildroot + Raspberry Pi)
- Integrating sensor using I2C bus (also experimented with SPI)
- Use of config.txt and including I2C options as part of Builroot
- Scripting modprobe calls for driver loading at startup
- Use of 3rd party library for string (JSON) handling
- Formatting numbers (math libraries)


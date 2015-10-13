# Watchdog Control Research

![alt tag](http://www.microchip.com/_images/ics/medium-dsPIC33EP256MU806-TQFP-64.png)

[Microchip ](http://www.microchip.com/_images/ics/medium-dsPIC33EP256MU806-TQFP-64.png)

**Requirements:**
* In order to integrate all the electrical devices on the platform we need a microncontroller board or a micro- controller.

**Primary Choice:**
* dsPIC33EP256MU806 

**Secondary Choice:**
* dsPIC33EP256MU810

**Third Choice:**
* ATmega2560 

**Research:**
* The dsPIC33EP256MU806 has 64 pins in the TQFP package and has 51 I/O available as well.
* This is the most efficient chip with the coolest number of available general purpose I/O.
* It has a free development environment as well as a free compiler in the C language.  

**Flow Chart:**

**I/O Estimations:**
* Collision Detector- 2 pins, digital input.
* Motion Detector- 1 pin, digital input.
* Mode Indicator- 4 pins, digital output.
* Health Display- 2 pins I^2C or 4 pins digital.
* Sound System- 1 pin, analog output.
* Motors- 6 pins, digital output.
* Rotary Encoder- 4.
* Mode Receiver- 4 UART.
* Location Receiver0 3 pins, digital input and 1 pin, analog input.
* IR Receiver- 1 pin, digital input.
* IR Transmitter- 1 pin, digital output.

***
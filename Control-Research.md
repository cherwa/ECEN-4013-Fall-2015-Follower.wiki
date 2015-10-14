# Watchdog Control Research

<a href="url"><img src="http://www.microchip.com/_images/ics/medium-dsPIC33EP256MU806-TQFP-64.png" align="center">

FIGURE C.1. MICRO-CONTROLLER [1]

**Requirements:**
* In order to integrate all the electrical devices on the platform we need a micro-controller board or a micro- controller.

**Primary Choice:**
* dsPIC33EP256MU806 
* [Datasheet](http://ww1.microchip.com/downloads/en/DeviceDoc/70616g.pdf) [2]

**Secondary Choice:**
* dsPIC33EP256MU810

**Third Choice:**
* ATmega2560 

**Research:**
* The dsPIC33EP256MU806 has 64 pins in the TQFP package and has 51 I/O available as well.
* This is the most efficient chip with the coolest number of available general purpose I/O.
* It has a free development environment as well as a free compiler in the C language.  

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

**Flow Chart:**
<a href="url"><img src="https://cloud.githubusercontent.com/assets/13893245/10484817/f7ba5b10-724c-11e5-88ac-275eaf502b21.PNG" align="left" height="600" width="650" ></a>    

***

##References
[1]Wall-E. 2015.     
[2]2015. [Online]. Available: http://ww1.microchip.com/downloads/en/DeviceDoc/70616g.pdf. [Accessed: 14- Oct- 2015].
***
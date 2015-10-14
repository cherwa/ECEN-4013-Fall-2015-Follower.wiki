# Wand Communication Research

## Mode Communication 

![alt tag](http://uk.farnell.com/productimages/standard/en_GB/GEPRM221-40.jpg)

FIGURE C.1. PRM211 CHIP [1]


**Requirements:**
* Needs to be able to tell the watchdog which mode it is in.

**Primary Choice:**
* PRM221 
* [Datasheet](http://www.lairdtech.com/brandworld/library/Product%20Brief%20-%20LT1110.pdf) [2]

**Secondary Choice:**
* RM-024-P10-M-20 

**Third Choice:**
* xBee

**Research:**
* The PRM221 chip has an onboard antenna and uses a UART interface to communicate between the micro-controller and the radio.
* The secondary choice works similarly to the primary choice, but utilizes a different frequency band.
***

## Location Beacon

![alt tag](https://cdn-reichelt.de/bilder/web/artikel_ws/A501/SFH_4550_01.jpg)     
FIGURE C.2. SFH4550 [3]

**Requirements:**
* Send out a beacon for the watchdog to find the control rod when it is in follower mode.
 
**Primary Choice:**
* SFH4550 
* [Datasheet](http://www.mouser.com/ds/2/311/SFH%204550,%20Lead%20(Pb)%20Free%20Product%20-%20RoHS%20Compliant-335475.pdf) [4]

**Secondary Choice:**
* VSLY5850

**Research:**
* The SFH4550 IR emitter works at 850nm and has 630mW output at 100mA.
* It will be easily found from over 20 feet away.
* The VSLY5850 is not as strong as the primary choice; the IR emitter works at 850nm and has a 300mW output at 100mA
* It has a faster signaling diode. 

###References
[1]Laird Technologies PRM211 Chip. 2015.      
[2]915 MHz Wireless Module, 1st ed. 2015.     
[3]SFH4550. 2015.      
[4]High Power Infrared Emitter (850 nm), 1st ed. 2015.
***
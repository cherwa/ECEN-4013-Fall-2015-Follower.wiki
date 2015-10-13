# Wand Communication Research

## Mode Communication 

**Requirements:**
* Needs to be able to tell the watchdog which mode it is in.

**Primary Choice:**
* PRM221 

**Secondary Choice:**
* RM-024-P10-M-20 

**Third Choice:**
* xBee

**Research:**
* The PRM221 chip has an onboard antenna and uses a UART interface to communicate between the micro-controller and the radio.
* The secondary choice works similarly to the primary choice, but utilizes a different frequency band.
***

## Location Beacon

**Requirements:**
* Send out a beacon for the watchdog to find the control rod when it is in follower mode.
 
**Primary Choice:**
* SFH4550 

**Secondary Choice:**
* VSLY5850

**Research:**
* The SFH4550 IR emitter works at 850nm and has 630mW output at 100mA.
* It will be easily found from over 20 feet away.
* The VSLY5850 is not as strong as the primary choice; the IR emitter works at 850nm and has a 300mW output at 100mA
* It has a faster signaling diode. 

***
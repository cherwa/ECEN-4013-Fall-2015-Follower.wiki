#Watchdog Communication Research

##Mode and Location Receiver

**Requirements:**
* The device must be able to detect where the control rod is up to 15 feet away and move to within five feet of the control rod. 

**Schematics:** 

**Flow Chart:**

**Primary Choice:**
* QSE113-ND (phototransistor) 
* HSDL-5420 (photodiode) 
* LM324DT (OPAMP) 

**Secondary Choice:**
* 490-7706-ND (Ultrasonic Transducer) 
* XBP24-AUI-001 (XBee RF module ) 

**Research:**
* IR LEDs are a good idea for the fact that they are simpler idea of locating the wand. 
* The photodiode would be used to determine the distance, but do to response time delay, the phototransistor is needed so that pulse signals coming from the wand can be detected. 
* The IR LEDs would be the best option for the fact that it would not require as much programing to make it work. 

***

##IR Transmitter
**Requirements:**
*
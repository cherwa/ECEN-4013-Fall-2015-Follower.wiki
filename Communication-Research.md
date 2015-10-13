#Watchdog Communication Research

##Mode and Location Receiver

**Requirements:**
* The device must be able to detect where the control rod is up to 15 feet away and move to within five feet of the control rod. 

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

##IR Transmission

**Requirements:**
* When motion is detected, fire a IR Packet. 

**Primary Choice:**
* Lumex OED-EL-1L2
* 771-BSH202215
* 863-NTR4003NT1G

**Secondary Choice:**
* EL-IR204/H16/L10
* 2N2222A BJT

**Third Choice:**
* Vishay VSMB390X01

**Research:**
* Once the IR LEDs were narrowed down, they were pretty similar.
* The differences include angle, radiant intensity, and price. 
* P-Channel Mosfet will be used as a switch that is modulating the IR LEDs at 56kHz.
* N-Channel Mosfet will be used to connect the circuit to ground.

## IR Receiver

**Requirements:**
* Device must be able to receive damage and health packets.

**Primary Choice:**
* TSOP4856

**Secondary Choice:**
* TOP34156

**Research:**
* IR LED emitters did not vary much once they were narrowed down. 
* The differences include angle, radiant intensity, and price. 

***



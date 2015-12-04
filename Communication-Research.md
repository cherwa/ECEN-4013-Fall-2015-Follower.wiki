#Watchdog Communication Research

##Mode and Location Receiver

**Requirements:**
* The device must be able to detect where the control rod is up to 15 feet away and move to within five feet of the control rod. 

**Schematic:**
![alt tag](https://cloud.githubusercontent.com/assets/13893245/10654392/4407e20c-782f-11e5-993f-d757b5dbd48e.png)

**Primary Choice:**
* QSE113-ND (phototransistor) 
* [Datasheet](https://www.fairchildsemi.com/datasheets/QS/QSE113.pdf) [1]
* HSDL-5420 (photodiode) 
* [Datasheet](http://www.everlight.com/file/ProductFile/PT15-21B-TR8.pdf) [2]
* LM324DT (OPAMP) 
* [Datasheet](http://www.st.com/web/en/resource/technical/document/datasheet/CD00000457.pdf) [3]

**Secondary Choice:**
* 490-7706-ND (Ultrasonic Transducer) 
* XBP24-AUI-001 (XBee RF module ) 

**Research:**
* IR LEDs are a good idea for the fact that they are simpler idea of locating the wand. 
* The photodiode would be used to determine the distance, but do to response time delay, the phototransistor is needed so that pulse signals coming from the wand can be detected. 
* The IR LEDs would be the best option for the fact that it would not require as much programing to make it work. 

**Note:**
* After unsuccessfully trying the first method, the secondary choice was decided to be used. 
* See Watchdog > Prototype > Communication for more details.       

***

##IR Transmission

**Requirements:**
* When motion is detected, fire an IR Packet. 

**Flowchart:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10654925/95fd09ce-7835-11e5-8f66-b4a3d5fd174d.png)

**Primary Choice:**
* Lumex OED-EL-1L2 (IR Emitter)
* [Datasheet](http://www.lumex.com/content/files/ProductAttachment/OED-EL-1L2.pdf) [4]
* 771-BSH202215 (P-Channel Mosfet)
* [Datasheet](http://www.mouser.com/ds/2/302/BSH202-350449.pdf) [5]
* 863-NTR4003NT1G (N-Channel Mosfet)
* [Datasheet](http://www.mouser.com/ds/2/308/NTR4003N-D-100326.pdf) [6]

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

**Flowchart:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10655252/a4396b4c-7838-11e5-950b-98d6a0d9319d.png)

**Primary Choice:**
* TSOP4856
* [Datasheet](http://www.mouser.com/ds/2/427/tsop48-542449.pdf) [7]

**Secondary Choice:**
* TOP34156

**Research:**
* IR LED emitters did not vary much once they were narrowed down. 
* The differences include angle, radiant intensity, and price. 

###References
[1]1st ed. 2015.         
[2]1st ed. 2015.        
[3]1st ed. 2015.          
[4]1st ed. 2015.       
[5]1st ed. 2015.      
[6]1st ed. 2015.     
[7]1st ed. 2015.     

***
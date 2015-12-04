#Watchdog Communication Prototype

##Wand Location

**Requirements:**

* The device must be able to detect where the control rod is up to 15 feet away and move to within five feet of the control rod.

**Block Diagram:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10747854/1ae2d65a-7c28-11e5-810f-b860b34c4cfd.png)

**Inputs and Outputs:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10747902/8804a4d4-7c28-11e5-82ce-48399ee8299e.png)

**Prototype:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10747905/8f086400-7c28-11e5-9470-1562849fcad9.png)

**Note:**
After trying our primary method, we decided to switch to our secondary option of XBee. The XBees are out of the box setup to use the as a RF bridge connection. RSSI pins send a PWM signal that varies. Duty cycle can be used to see strength of signal 
XBees can send information to the watchdog behind obstacles.

![](https://cloud.githubusercontent.com/assets/13893245/11600597/679c97fe-9a93-11e5-9cd1-2a07c16945a9.jpg)

FIGURE 1.C: X-BEE [1]
 
***

##MIRP 

**Block Diagram:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10747961/10429d2e-7c29-11e5-9451-b8e8a9cd2885.png)

**Prototype:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10748333/09798724-7c2d-11e5-820e-fecd841e34a9.jpg)

###IR Transmission

**Requirements:**
* When motion is detected, fire an IR Packet.

**Inputs and Outputs:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10748194/bc864732-7c2b-11e5-8439-ba2ff179f0f2.png) 

**Flow Chart:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10747967/1971eaf8-7c29-11e5-8698-f257546af7c8.png)

***

###IR Receive

**Requirements:**

* Device must be able to receive damage and health packets.

**Inputs and Outputs:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10748195/bd7fce88-7c2b-11e5-94c9-3943859f6879.png)

**Flow Chart:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10747968/1aa1d29e-7c29-11e5-8e66-b142d7e4923b.png)

##References
[1]2015.

***

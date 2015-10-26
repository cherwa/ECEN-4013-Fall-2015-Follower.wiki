#Watchdog Motors Research

##Motors/ Robot Platform Research
**Requirements:**
* The device must be able to do a full rotation in 60 seconds.

**Flow Chart:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10739666/c18e1826-7beb-11e5-866b-2548503b43a3.png)     

**Primary Choice:**
* Rover5 (ROB-10336)
* [Datasheet](https://www.pololu.com/file/0J467/Rover%205.pdf) [1]

**Secondary Choice:**
* Magician (ROB-10825) 
* Wild Thumper (ROB-11056)

**Research:**
* Rover5 is the best option because it has the lowest price with highest torque.
* It also comes preassemble, while the others have to be built. 
* The Wild Thumper has the best robot chassis frame, but it is high in cost.
* All the platforms will operate at 5.0V and would be operated by pulsating them on and off. 

***

##Motor Encoders

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10739771/54ba962e-7bec-11e5-92e6-d208417310f0.png)

FIGURE 1.M ROVER5 ENCODERS [2]

**Primary Choice:**
* Encoders that come with Rover5

**Secondary Choice:**
* Codewheel Sticker CW-32 
* AMT 102-V

**Research:**
* The encoders that come with the Rover5 is sufficient enough for what is needed, since the watchdog speed is slow enough that the precision is not required. 
* The other encoder cost a bit more and would have to be installed. 
* While researching how to implement the encoders I found that they added a layer of complexity that was not needed.
* The final deciding factor was that if our robot did slip then it would still see the wand in the direction needed to correct its self so that it could head toward the wand.

###References
[1]1st ed. 2015.
[2]Rover 5 Encoders. 2015.
***
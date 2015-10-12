#Watchdog Motors Research

##Motors/ Robot Platform Research
**Requirements:**
* The device must be able to do a full rotation in 60 seconds.

**Datasheet:**

**Primary Choice:**
* Rover5 (ROB-10336)

**Secondary Choice:**
* Magician (ROB-10825) 
* Wild Thumper (ROB-11056)

**Research:**
* Rover5 is the best option because it has the lowest price with highest torque.
* It also comes preassemble, while the others have to be built. 
* The Wild Thumper has the best robot chassis frame, but it is high in cost.
* All the platforms will operate at 5.0V and would be operated by pulsating them on and off. 

***
##Motor Control
**Requirements:**
* Cannot be a prebuilt micro-controller/ motor control circuit board.

**Datasheet:**


**Primary Choice:**
* L298N

**Secondary Choice:**
* SN754410

**Research:**
* The L298N can output the voltage and current required to operate the motors.
* It all has extra enable pins that can all more control of stopping the motors from operating.
* L298N is simpler to implement. 
* The one good thing about the SN754410 has over the L298N is that it could give the motor high or low voltage depending on whether the input is high or low.

***



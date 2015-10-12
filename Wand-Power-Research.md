# Control Rod Research

**Requirements:**
* Will power all electronics on the control rod for a maximum of two hours
* Electronics will draw ~250mA at ~3.3V  

**Datasheet:**

**Primary Choice:** 
* Duracell Rechargeable 

**Secondary Choice:**
* iXcc Power Bank

**Research:**
* Since there is limited space, smartphone power banks are a good option.
* Another option would be 3 NiMh batteries, since a 250mA at 3.3V only needs to be provided. 

***

# Control Rod Power Regulation

**Requirements:**
* Must be able to provide 3.3V and up to 250mA of current for a maximum of two hours.
* Must have a small form factor.

**Datasheet:**

**Primary Choice:** 
* Pololu S7V8F3

**Secondary Choice:**
* LM2937ET

**Research:**
* Switching regulators are much more efficient.
* Switching regulators will require more circuitry than a linear regulator.
* Linear regulators will have lower noise/ripple.
* Linear regulators can only step down voltage, not step up like a switching can.
* Linear regulators are easier to implement and are less costly. 

***

# Motor Battery Research

**Requirements:**
* Power four DC motors for a maximum of two hours.
* Motors will draw ~300mA at ~6.0V-7.2V

**Datasheet:**

**Primary Choice:** 
* AmazonBasics AA High Capacity

**Secondary Choice:**
* Duracell Rechargeable 

**Research:**
* LNi-Mh rechargeable can provide high output current with low voltage and are long lasting.
* LiPo batteries could be an option, but might be an overkill for just running the motors.
* Ni-Mh is highly recommended for running DC motors.
* Alkaline batteries will not provide enough output current to be sufficient.

***
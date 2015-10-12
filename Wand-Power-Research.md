# Control Rod Research

**Requirements:**
* Will power all electronics on the control rod for a maximum of two hours.
* Electronics will draw ~250mA at ~3.3V.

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
#Wathchdog Battery Monitor Research

**Requirements:**
* Be able to visually tell if the watchdog batter is on/off and what the charge percent is.
* Must be low power consumption.    

**Option 1:**
* Use a quart comparator chip LM339 to drive four LEDs that will visually show the percentage charge on the battery to the user. 
* Will require a lot of external circuitry such as a Zener diode for a reference voltage, and a handful of resistors to chop the voltage into different levels and also to limit the current following the LEDs.

**Option 2:**
* Use a ADC to change the analog battery voltage into a digital voltage which would then be input to the micro-controller to be interpreted.
* A software algorithm can be used to determine the charge on the battery and output to four LEDs to visually indicate the charge left on the battery. 

**Primary Choice:** 
* Quad comparator method (Option 1)

**Secondary Choice:**
* ADC method (Option 2)

**Research:**
* Originally, a VU meter was thought to be used, but that might not be the best option, since a very narrow voltage measurement range is needed.
* Conventional battery monitoring methods, such as on an average laptop, are quite complex.  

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
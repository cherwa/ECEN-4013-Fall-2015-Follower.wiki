# Watchdog Electronics Battery and Motor Battery Research

**Requirements:**
* Power all electronics on the watchdog for maximum of two hours.    
* Electronics will draw ~100mA at ~5V and ~400mA at 3.3V.
* Power 4 DC motors for a maximum of two hours.
* Motors will draw ~300mA at ~6V-7.2V.

**Datasheet:**

**Primary Choice:** 
* Venom 20C 2S

**Secondary Choice:**
* LiPo Onyx 2S

**Research:**
* LiPo is highly recommended for high current and long power endurance applications.
* LiPo will give us sufficient man for running the robot a minimum of two hours.

***

# Watchdog Power Regulation Research

**Requirements:**
* Must be able to provide 5 volts and up to 1000mA of current
* 3.3 volts and 200mA of current for a maximum of two hours.     

**Datasheet:**

**Primary Choice:** 
* TI PTH08080W, Pololu S7V8F3,  MAX16909 

**Secondary Choice:**
* TI PTH08000W, Adafruit TSR12433, TI PTN78020W

**Third Choice:**
* The third choice would be to use a smaller capacity LiPo battery to drive the electronics and a separate set of Ni-Mh batteries to drive the motors. 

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



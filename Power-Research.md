# Watchdog Electronics Battery and Motor Battery Research

**Requirements:**
* Power all electronics on the watchdog for maximum of two hours.    
* Electronics will draw ~100mA at ~5V and ~400mA at 3.3V.
* Power 4 DC motors for a maximum of two hours.
* Motors will draw ~300mA at ~6V-7.2V.

**Datasheet:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10655511/e3131744-783a-11e5-8d17-aeec2591a132.png)

**Primary Choice:** 
* Venom 20C 2S 
* [Datasheet](https://system.netsuite.com/core/media/media.nl?id=1760869&c=1327152&h=dd21074dd6e7416e6499&_xt=.pdf) [1]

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

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10655556/4f433d9a-783b-11e5-859a-f80f01f13a20.png) 

**Primary Choice:** 
* TI PTH08080W
* [Datasheet](http://www.farnell.com/datasheets/1766996.pdf) [2]
* Pololu S7V8F3
* [Datasheet](https://www.pololu.com/product/2118) [3]
* MAX16909 
* [Datasheet](https://datasheets.maximintegrated.com/en/ds/MAX16909.pdf) [4]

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

#Watchdog Battery Monitor Research

**Requirements:**
* Be able to visually tell if the watchdog batter is on/off and what the charge percent is.
* Must be low power consumption.    

**Option 1:**
* Use a quad comparator chip LM324DT to drive four LEDs that will visually show the percentage charge on the battery to the user. 
* Will require a lot of external circuitry such as a Zener diode for a reference voltage, and a handful of resistors to chop the voltage into different levels and also to limit the current following the LEDs.
* [Datasheet](http://www.mouser.com/ds/2/389/CD00000457-470912.pdf)       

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


##References
[1]1st ed. 2015.       
[2]1st ed. 2015.
[3]Pololu.com, 'Pololu Adjustable Step-Up/Step-Down Voltage Regulator S7V8A', 2015. [Online]. Available: https://www.pololu.com/product/2118. [Accessed: 26- Oct- 2015].          
[4]1st ed. 2015.
[5]1st ed. 2015.
***
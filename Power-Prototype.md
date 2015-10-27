#Watchdog Power Prototype 

## Watchdog Electronics Battery & Motor Battery

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10740111/5b6a6c72-7bee-11e5-8eee-304097f4bac8.jpeg)

**Requirements:**
* Power all electronics on the watchdog for maximum of 2 hours.
* Electronics will draw ~1000mA at ~5v and ~400mA at 3.3v. 
* Power 4 DC motors for a maximum of 2 hours -motors will draw ~2000mA at ~6v-7.2v. 

**Prototype:**
* Venom 5000maH 7.4 volt Lithium Polymer battery. 

**Test Procedure:**
* To make sure we are sourcing enough current from the battery to meet our required 2 amps, the following test procedure was conducted.
* The Battery was connected in series with a 10 ohm 10 watt resistor, and allowed to discharge for 2 hours. 
* The voltage level on the battery was measured every 15 minutes and the following data was collected. 
* From the results of the experiment we can conclude that the battery capacity will be more than sufficient for powering the motors and electronics on the watchdog.

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10739956/800a767c-7bed-11e5-93bc-a8e64e63fda9.png)

***

##Watchdog Power Regulation

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10740252/375a789e-7bef-11e5-8bd5-3cb3a67a74b4.jpeg)

**Requirements:**
* Must be able to provide 5 volts and up to 1000 mA of current, and 3.3 volts and 200mA of current for a maximum of 2 hours.

**Prototype:**
* The prototype regulator consisted of a 5v SMPS followed by a 3.3 volt linear power supply behind it.

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10740151/8f56474a-7bee-11e5-849d-b47b38e0cc57.png)

**Test Procedure:**
* To test the voltage and current characteristics an input voltage was ramped between 3 and 9 volts and meters were attached to the output voltage test points.

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10740180/c9841a28-7bee-11e5-841c-f571dc0a67cf.png)

***

##Battery Monitor

**Requirements:**
* Be able to visually tell if the watchdog battery is on/off and what the charge % is. 
* Must be low power consumption.

**Prototype:**
* 4-bit comparator chip to compare discrete predetermined voltage levels against the battery voltage level to approximate how much power is left in the battery.

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10748461/34be8ac8-7c2e-11e5-9acf-fce49a9b5bfc.PNG)

**Test Procedure:**
* To make sure the battery monitor was behaving correctly, an input voltage was ramped from 8 volts down to 5 volts to test the cutoff voltage of each LED. 
* The cutoff voltages for each LED were slightly different than calculated.  This could be due to error in the value of the resistors.

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10740410/2253475e-7bf0-11e5-8831-48f373fb6bb8.png)

***


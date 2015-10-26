# Wand Power Prototype

## Control Rod Battery 

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10740480/818bba58-7bf0-11e5-9ae4-284eaa206dd8.jpeg)

**Requirements:**
* Will power all electronics on the control rod for a maximum of 2 hours. 
* Electronics will draw ~250mA at ~5v.

**Prototype:**
* 4x AA Duracell Alkaline battery pack.

**Test Procedure:**
* To make sure we are sourcing enough current from the battery to meet our required 250 milliamps, the following test procedure was conducted.
* To test our battery capacity a 10 ohm 10 watt resistor was connected in series with the battery. 
* The battery was allowed to discharge for 2 hours with a voltage reading taken every 15 minutes.
* From our results, we can conclude that using this battery pack will be more than sufficient for powering our electronics on the control rod.

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10740564/e78cff4c-7bf0-11e5-985e-b04cc3b7ba4a.png)

***

##Control Rod Power Regulation

![alt tag]()

**Requirements:**
* Must be able to provide 5 volts and up to 250 mA of current for a maximum of 2 hours. 
* Must have a small form factor.

**Prototype:**
* The prototype consisted of a 5 volt SMPS step-up regulator Pololu S7V7F5 to boost the 4.8 volt maximum battery pack voltage up to a stable 5 volts.
* The maximum output current is rated for 500mA when stepping up voltage which is more than sufficient for our needs.

**Test Procedure:**
* To test the voltage and current characteristics an input voltage was ramped between 2.7 and 5.0 volts and meters were attached to the output voltage.

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10740704/9bd08e60-7bf1-11e5-9e27-06feed8cbdae.png)

***
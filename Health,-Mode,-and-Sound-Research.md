# Health Research
**Requirements:**

**Primary Choice:**
* 4-digit 7-segment display
* Adafruit #878     
      
**Primary Research:**
* Array of 7-segments only requires two pins to communicate digit changes by using a serial data protocol called I2C.     
* 7-segment display is highly legible.
* 7-segment has example code for implantation from the manufacturer. 

**Secondary Choice:**
* 3 individual 7-segment display
* Sparkfun #COM-09191

**Secondary Research**
* With three 7-segement displays, assuming that only the number "1" must be displayed on the 3rd, 16 pins would be needed.
* These outputs can be multiplexed into just 4 bits and logic gates can be used to convert the compressed value into 16 outputs.

**Datasheets:**
***
# Mode Research
**Requirements:**

**Primary Choice:**
* 2 LEDs of different colors
* Free from method's kit   

** Primary Research:**
* LEDs' implementation is simple.
* LEDs' only require two pins.
* Since the condition that lights these LEDs is mutually exclusive, a single pin can be used if an inverting transistor is placed before one of the LEDs. 

**Secondary Choice:**
* Sparkfun #COM-10191

**Secondary Research:**
* Requires three pins. 
* RGB LED has a maximum forward current of 60mA (20mA per diode).

**Datasheets:**
***
# Sound Research
**Requirements:**

**Primary Choice:**
* 3" 1W Speaker
* Adafruit #1313 

**Primary Research:**
* 50 grams in weight is preferred since the speakers have the potential to become exponentially heavier as size increase.
* This speaker outputs 1W and will be sufficiently loud.

**Secondary Choice:**
* 2" 0.5W Speaker
* Sparkfun #COM-09151

**Secondary Research:**
* The speaker only outputs 0.5W.
* It runs the risk of sounding fuzzy at high volumes, but it is still a cheap, lightweight option speaker. 

**Third Choice:**
* 4" 20W Speaker 
* Adafruit #1732

**Third Research:**
* This speaker weighs 250 grams and can output 20W of power. 
* Frequency response of 60Hz to 24kHz.
* All the other speakers do not have a listed frequency response.

**Datasheets:**
***

#Amplifier
**Requirements:**

**Primary Choice:**
* Op-Amp
* Digikey #497-8110-2-ND

**Primary Research:**
* This op-amp has a minimum passing Gain Bandwidth Product of 1.35.
* This speaker outputs 1W and will be sufficiently loud.

**Secondary Choice:**
* 2" 0.5W Speaker
* Sparkfun #COM-09151

**Secondary Research:**
* The speaker only outputs 0.5W.
* It runs the risk of sounding fuzzy at high volumes, but it is still a cheap, lightweight option speaker. 

**Third Choice:"
* 4" 20W Speaker 
* Adafruit #1732

**Third Research:**
* This speaker weighs 250 grams and can output 20W of power. 
* Frequency response of 60Hz to 24kHz.
* All the other speakers do not have a listed frequency response.

**Datasheets:**
***

# Flow Chart
***
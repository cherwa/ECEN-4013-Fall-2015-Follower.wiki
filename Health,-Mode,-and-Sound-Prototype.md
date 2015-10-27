#Health, Mode, and Sound Prototype

## Health 

**Flow Chart:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10759903/ffb14c3a-7c87-11e5-8feb-3d53b6bd7d7f.PNG)

***

## Mode

**Flow Chart:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10759905/03675248-7c88-11e5-9c6b-92537ac8bdba.PNG)

***

## Sound

###Audio Amplifier

**Schematic:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10759468/69426a74-7c85-11e5-9711-3c45b861aa03.PNG)

**PCB Layout:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10759686/bce631a0-7c86-11e5-8b41-d9086d5a23f3.PNG)

**Inputs:**
* Left Channel In
* Right Channel In

**Outputs:**
* Left Channel Out
* Right Channel Out

**Calculations:**
* Vout = Gain*Vin           
* Vin = 100mV, Vout = 1V           
* Gain = Vout/Vin           
* Gain = 10       

**Final Values:**
* fc = 15 HZ 
* Rf = 100kΩ 
* Ri = 10kΩ 
* Cin = 1µF 
* Cp = 1 µF  
* If the input is 100mV between 20Hz and 20kHz, the expected output is 1V at the same frequency.

**Flow Chart:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10759900/fa966fa0-7c87-11e5-9250-feffca4e053e.PNG)

***

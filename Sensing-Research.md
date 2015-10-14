#Watchdog Collision/Motion Detection Research

##Collision Sensor

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10456495/4d54b3e8-7187-11e5-8394-aface8028190.png)

**Requirements:**
* No requirements give for collision.
* Must follow the wand from up to 15 feet away, and must stop within five feet. 

**Datasheet:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10485919/2b2df9b6-7252-11e5-876b-6cdbe9e3d52e.PNG)

**Primary Choice:**
* Physical Sensor 

**Secondary Choice:**
* IR Sensor

**Third Choice:**
* Ultrasonic Sensor

**Research:**
* Physical sensor is easier to implement.
* It is by far the cheapest option.
* Ultrasonic sensors either cost too much or are unreliable from a from a physical standpoint if an off-brand version is purchased.
* IR sensor is fairly cheap, but overcomplicates the problem.  

**Flow Chart:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10485589/a2345aca-7250-11e5-8ffa-99ccdd75ab8e.PNG)

##Motion Detector

**Requirements:**
* Device must rotate and perform motion checks every 30 degrees.
* Must be able to sense motion up to 20 feet.
* Must complete a full rotation in 60 seconds. 

**Datasheet:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10486393/5fc19ea6-7254-11e5-8983-380bb0c1e7b2.PNG)

**Primary Choice:**
* MC1603112 
* [Datasheet](https://github.com/cherwa/ECEN-4013-Fall-2015-Follower/files/13271/bltn_eng_pir.pdf) [1]

**Secondary Choice:**
* AMN44121 

**Third Choice:**
* AMN43121

**Research:**
* IR is the simplest way to go about detecting motion.
* It is relatively simple to set up and integrate into the project.
* Sensor picked is based on its range and price.
* Other sensors do not quite detect far enough for requirements or are more expensive than the primary choice.

**Flow Chart:**

![alt tag](https://cloud.githubusercontent.com/assets/13893245/10486092/fd7199b4-7252-11e5-81a3-94377b8b97c6.PNG)

##References
[1]1st ed. 2015.

***
### Task 2.1:Problem definition by listing objectives,constraints and functions.
|   Problem Definition  |
|-----------------------|
|The device is error free,with this the user will be benefited with right information.The device will do quick recognition. Due to quick recognition ,user will not get bored with this device.The device has capability of working automatically along with smooth braille display,which will not hurt user's fingers.
Device is small in size and has minimum weight .The device is affordable.
The device should pair with mobile,read and translate the given input into braille code.|






## Task 2.2: Inputs and outputs of the system and represent black box mode


| Inputs  |Outputs|
|---------|-------|
|1.Voice command |notification|
|2.Power supply| |converted to braille |
|3.Command buttons||time lap functioning|




## BLACK BOX REPRESENTATION
![](https://user-images.githubusercontent.com/47137953/52962608-8a2c3a80-3352-11e9-944e-99ac55c0d0f2.png)






## Task 2.3: List the functions of the system

|functions|
|---------|
|1.Accepting the input .|
|2.Recognize letters and convert it into braille.|
|3.Recognize voice and convert it into braille.|



## GLASS BOX REPRESENTATION
![](https://user-images.githubusercontent.com/47137953/52962351-e5116200-3351-11e9-871e-3090aae0845f.png)


## FUNCTIONAL TREE
![](https://user-images.githubusercontent.com/47137953/52967396-d1202d00-335e-11e9-83d2-66eba376d436.png)

## BEHAVIOUR TABLE

|SL.NO|ACTION|SYSTEM BEHAVIOUR|
|-----|------|----------------|
|1    |TURNING ON THE MACHINE|---  |
|2    |GIVE INPUT TO MACHINE|TRANSLATING|
|3    |       ---           |NOTIFICATION LIGHT|
|4    |PUT FINGER ON BRAILLE BOARD|MOVEMENT OF SOLENOIDS|
|5    |READING |       ---    |

## TRANSLATING
Input through PC.

PC to  arduino.

Arduino to (bread board+L293D motor driver)

(bread board+L293D motor driver) to solenoid or actuators



## MORPHOLOGICAL CHART
|FUNCTION NAME| MEANS 1|MEANS 2| MEANS 3|
|-------------|--------|-------|--------|
|1.Input      |text    |text+voice|text+voice|
|2.power supply|battery|plug and use|battery|
|3.Output      |braille display|braille display|braille display(or led lights)+beep sound|
|4.shape   |card board|box   |bottle|

Mean 1:
-basic model,non portable.

Mean 3:
-advanced shape,portable,feasible.

![](https://github.com/m-division-2018-2019/Team-6/commit/ab61feaa90a5b1a55b2ad40795f3327e53fa4115)


Mean 1



![ex 01](https://user-images.githubusercontent.com/47137953/52994505-a2d93680-33cc-11e9-9872-736ab43ec70e.jpeg)
![s 4](https://user-images.githubusercontent.com/47137953/52995411-69ee9100-33cf-11e9-8656-d768f9bc7cde.jpeg)


Mean 2

![ex 2](https://user-images.githubusercontent.com/47137953/52993949-cc915e00-33ca-11e9-87c3-c537c5867e80.jpeg)


Mean 3


![e x0 3](https://user-images.githubusercontent.com/47137953/52994310-fac36d80-33cb-11e9-8f24-315af33467c9.jpeg)





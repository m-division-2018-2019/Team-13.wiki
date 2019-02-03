 
## ENGINEERING EXPLORATION COURSE PROJECT
## Team Number-13
### Need Statement-Gesture Based Robotics 
Members:

1 Ruthika Hosmani

2 Rutuja Kage
 
3 Rohit Kurdekar

4  Harshavardhana B

### Need statement

Gesture based robotics is slowly gaining its momentum in industrial applications. A science museum is interested in showcasing this new trend. 

### Introduction

 Everyone wishes to control everything  sitting in one  chair and controlling things.In this project, we will design a simple Hand Gesture Controlled Robot using Arduino. Technically this robot is controlled by the tilt of the hand.A gesture controlled robot is controlled by using hand in place of any other method like buttons or joystick. Here one only needs to move hand to control the robot.Everyone wishes to control everything  sitting in one  chair and controlling things.In this project, we will design a simple Hand Gesture Controlled Robot using Arduino. Technically this robot is controlled by the tilt of the hand.
Gesture control is very helpful for handicapped and physically disabled people to achieve certain tasks,such as driving a vehicle.Gestures can be used to control interactions for entertainment purposes such as gaming to make the game player's experience more interactive.  

![](https://www.elementzonline.com/image/cache/catalog/data/Projects/RF%20flex/rfflex-500x500.JPG)

Existing Solutions:  
### 1. Gesture controlled wheel chair
In case a person is unable to move the wheelchair even with joystick or voice command, an alternative is gesture-controlled wheelchair. The wheelchair moves as per user’s finger gestures. 
The gesture signals are fed to ATmega32 microcontroller, which processes the information to control four DC motors in order to move the wheelchair in any desired direction.Flex sensors are widely used to convert finger gestures into equivalent electrical signals. These are actually variable resistors, whose resistance changes when these are bent in either direction. This change in resistance is converted into an equivalent voltage, which can be used for further processing. Major building blocks of the system are flex sensors, microcontroller ATmega32, motor driver L293D, DC motors, LCD display and LED indicators.

ADVANTAGES :It is easy to design and manufacture as all the components are easily available. It is portable and hence can be placed anywhere. It has low cost of manufacturing .Power consumption is less.

DISADVANTAGES:If power supply fails system won’t work ,Failure of device/components may have dire consequences, fatal accidents can occur.

## Components

![](https://electronicsforu.com/wp-contents/uploads/2018/05/Authors-prototype-including-sensor-arrangement-attached-to-a-hand-glove-332x500.jpg)

|Sl|electrical              |mechanical|mechanism and working            | Application                                   |
|--|------------------------|--------- |---------------------------------|-----------------------------------------------|
|1 | Flex sensor            |          |variable resistor                |converts finger gestures into analogue voltages|             
|2 |ATmega34 microcontroller|          |used as an embedded system       |move the wheelchair in the desired direction   |   
|3 |LCD                     |          |displays screen by blocking light|displays messages                              |
|4 |                        |DC motors |electrical to mechanical energy  |move the wheelchair in 4 directions            |      
|5 |LED indicators          |          |emits light when activated       |indicate the wheelchair’s direction of movement|


### 2. Hand Gesture Controlled Appliance Switch
Every one of us felt an electric shock in our lifetime.In this we are using photo resistor, LM741 Op-Amp ,4017 IC. When you take your hand over the photo resistor while the switch is off, it will turn the appliance on. For the second time, when you take your hand over the photo resistor again, it will toggle the switch and switch off the appliance. This change in voltage is sensed by LM741 Op-Amp and this will in turn control 4017 IC output which is connected to the AC light through relay module. So, each time we move our hand over the LDR, the intensity of light drops and it will either switch on or off the AC load.

ADVANTAGES:Speed and sufficient reliable for recognition system. Good performance of the system. Simple, fast, and easy to
implement.

DISADVANTAGES:Irrelevant object might overlap with the hand. Wrong object extraction appeared if the objects larger than the hand. 

## Components:
1. Arduino mega 2560
2. IR sensor
3. channel relay 
4. DC motor
5. Potentiometer 10K
6. Breadboard
7. jumper wires 
8. LED
9. DC Motor
10.Motor driver L293D
11.4017 IC
12. LM741 Op-amp

https://hackster.imgix.net/uploads/attachments/697982/img_20181222_000026_1_2_pGqS2eci02.jpg?auto=compress%2Cformat&w=900&h=675&fit=min
![](https://www.electronicshub.org/wp-content/uploads/2015/12/Hand-Gesture-Controlled-Robot-Image-7.jpg)

## Components and their mechanism
|S1|Electrical        |Mechanical        |Mechanism and Working principle |Application|
|--|------------------|------------------|--------------------------------|------------|
|1 |Arduino mega 2560 |                  |receive and send information|activates the motor|
|2 |IR sensor         |                  |sense near by objects|capture intensity of physical activity|
|3 |channel relay     |                  |works on electromagnetic attraction|transmit the signals to the receiver|
|4 |Breadboard        |                  |construction base|making temporary circuits and prototyping |
|5 |Op-amp            |                  |performs various operations|sense the change in voltage|
|6 |                  |Motor Driver L293D|control 2 DC motor|allows DC motor to drive on either direction|
|7 |jumper wires      |                  |connect components|interconnect the components of the breadboard|  
|8 |                  | DC Motors        |Electrical energy to mechanical energy||
|9 |9 Volt Battery    |                  |chemical to electrical energy|source of energy to drive the motor|
|10.|Potentiometer    |                  |provides variable resistance|in the regulator|
|11.|LED              |                  |emits light when current flows|emits light when activated |
|12.|4017 IC          |                  |||


### 3. Unmanned ground vehicle(UGV)
The aim of this mode is to enable gesture functioning of the unmanned ground vehicle without base station assistance. To accomplish this operation,  hand gesture commands need  to be  acquired  using  inertial  measurement  unit  and  then  be transferred wireless using zigbee technology.

ADVANTAGES: Unmanned robotics can learn or gain new capabilities without outside assistance , It can adjust the strategies based on the surroundings , It can adapt to the surroundings without outside assistance and it can develop the sense of ethics regarding mission goals .The technology programmed into the unmanned robotics then it allows the soldier to spot out the enemies on the patrol or waiting to ambush our soldiers , It can help save the lives , Unmanned robotics can stop out the enemy snipers in the area which is one of the deadliest weapons used in any form of the warfare .

DISADVANTAGES: UGVs are not a reliable as the human , many of these vehicles are stealthy vehicles that are not capable of detecting where the enemy soldiers are , and even developing the detailed description of the enemy household and the autonomous robots still require regular maintenance as all machines .
UGVs are likely to over heat in many situations , and once they overheat they are stuck in that same position until the vehicle is cooled down , So , if the UGV gets stuck in the enemy house it blows its cover of being a stealthy soldier and warns the enemy that these soldiers are coming in for an attack .

![](https://www.online-sciences.com/wp-content/uploads/2016/08/Unmanned-ground-vehicle-1.jpg)

## Components:
 1. Arduino Microcontroller
 2.Servo motor
 3.DC Motor 
 4.Inertial Measurement unit(IMU)
 5. Zigbee Radio Modem 
 6. 78XX ICS 
 7. Electromagnetic Compass
 8. Module GPS Receiver 
 9. H-Bridge
 10. Lithium Polymer Battery 
 11. FTDI Chip 
 12. Webcam 
 13. 2X Relay Board IR sensors 
 14. Nickel-Cadmium Battery

## Components with mechanism
|Sl|electrical               |mechanical |mechanism and working            | Application                          |
|--|-------------------------|-----------|---------------------------------|-------------------------|
|1 |Arduino Microcontroller  |           |receive and send information|receives  signals and performs movement|             
|2 |                         |Servo motor|push or rotate an object with great precision |control the turn of the UGV |   
|3 |                         |DC Motor   |electrical to mechanical energy| for  the  UGV movement|
|4 |IMU                      |           |detecting linear acceleration|tracks the orientation of the hand used|      
|5 |Zigbee Radio Modem       |           |converts data|provide  wireless  data transfer for auto mode|
|6 |78XX ICS                 |           |detect motion|used  in the  obstacle avoidance  mechanism|
|7 |Electromagnetic Compass  |           |provide direction|acquire  the  direction of UGV|
|8 |Module GPS Receiver      |           |used for navigation|for  obtaining  location  co-ordinates|
|9|Lithium Polymer Battery   |           |converts chemical to electrical energy|power soucre|
|10|Webcam                   |           |captures videos|provides the video required for UGV vision|
|11|Nickel-Cadmium Battery   |           |converts chemical to electrical energy|powering up different components|

### 4. Gesture Mouse

AIR Mouse is also called gesture-controlled mouse and it works based on hand gesture. In this project an accelerometer is used for measuring the tilt of hand in X and Y direction and moves the cursor according the tilt.
In the project two types of circuit are used, one is the transmitter circuit and other is the receiver circuit. Transmitter circuit makes use of MPU6050 series of accelerometer, which is connected to Arduino through I2C communication. The data is transferred to receiver Circuit using RF module, ASK433. Two switches are also used in transmitter circuit to work as Left Click and Right Click.
In the receiver side an Arduino Leonardo is used. The purpose of using Arduino Leonardo is that it supports HID (Human Interface Device). HID allows us to control the mouse and Keyboard of our PC or Laptop.
![](http://www.circuitstoday.com/wp-content/uploads/2017/11/Air-Mouse-Circuit-Using-Arduino-Accelerometer.jpg)


## Components:
1. Arduino Leonardo
2. Arduino Nano
3. Accelerometer MPU6050	
4. RF Module ASK433	
5. Switch Momentary	
6. Switch DPDT 
7. Resistance 10K	
8. Battery 9 Volt	
9. Battery Holder		
10. USB Cable	


## Components with mechanism
|Sl|electrical          |mechanical|mechanism and working                           | Application               |
|--|--------------------|----------|------------------------------------------------|---------------------------|
|1|Arduino Leonardo     |          | used for connection SCL and SDA pin of MPU6050 |controls mouse and keyboard|
|2|Arduino Nano	        |          |receive and send information     |receives the data from accelerometer|                          
|3|Accelerometer MPU6050|	   |connected to interrupt pin of Arduino that is D2|supports I2C communication|
|4|RF Module ASK433     |          |transmit and/or receive radio signals|transfer data to receiver circuit|                                         
|5|Switch Momentary     |          |used in the power line of RF Receiver|used for ON/OFF of the RF Receiver|
|6|Switch DPDT          |          |separate two circuits electrically |used to Enable/Disable the mouse|
|7|Resistance 10K	|          |control flow of current|offers resistance|
|8|Battery 9 Volt       |          |chemical to electrical energy|powering up different components|
|9|USB Cable            |          |connects the mouse to device|connects the mouse to device|


 ### 5. Gesture-Controlled Lock 
Control a lock by inputting a password via hand gestures.This project is easy to make and use. Feel free to use any kind of servo or latching mechanism with this project. This is meant to be a starting platform for a gesture based lock. Onto building.

![](https://hackster.imgix.net/uploads/attachments/253696/dsc_1519_oLGnpGMKba.JPG?auto=compress%2Cformat&w=1280&h=960&fit=max)

## components:
1. Aurdino Uno
2. LED - RGB Diffused Common Cathode
3. Adafruit standard LCD 
4. Resistor 4.75k ohm 
5. jumper wires 
6. resistor 1k ohm  
7. Sparkfun APDS 9960

## components with mechanism
|sl.no|Electrical           |mechanical|mechanism and working  |Application |
|-----|---------------------|----------|------------|------------|
|1    |aurdino uno          ||to store the data|                                       | 
|2    |LED                  ||it generate combination colors|                          |
|3    |adafruit standard LCD||displays the text |                                       |
|4    |Resistor 4.75k ohm   ||controls current|controls the electrical circuit     |
|5    |jumper wires         ||connect two points|                               |
|6    |resistor 1k ohm      ||controls the electrical circuit|                          |
|7    |Sparkfun APDS 9960   ||offers light,color measuring, gesture sensing||


# 6.Smartphone Controlled Arduino 4WD Robot Car
This is a smartphone-controlled Arduino 4WD robot car or Bluetooth Arduino robot. It can move forward and backward, left and right, change its speed, turn on / off front and back lights and also it can horn.Cause everyone are so fascinated about the gesture.So it has become a new technological trend in the 21st century.![](https://hackster.imgix.net/uploads/attachments/308603/zastavka_xqhMD0RmIi.jpg?auto=compress%2Cformat&w=900&h=675&fit=min)

## Components and their mechanism
|S1 no.|Components                            |Mechanism and Working principle                 |Applications             |
                                          
|1.    |Arduino Uno R3 Board                  |receives and send information                   |activates the motor      |
|2.    |Chassis 4WD with DC Motor and Wheel x4|DC motor activates the car wheels               |It helps to move vehicle |
|3.    |Motor Driver L298N x2                 |low-current control signal into a higher-current|Used in automobile       |                              
|4.    |Bluetooth module HC-06                |Connects the devices                            |Wireless connection      |
|5.    |Li-ion battery 18650 x2               |Activates the battery                           |Used to start the device |           
|6.    |lEDs + resistors 220 Ohm x4           | Electroluminescence                            |Electronics devices      |
|7.    |buzzers                               |Audio signalling                                |Security                 |


### 7.Gesture Controlled Watchband
This project is a form of wearable electronic gadget that could be easily be used for personal use while working out or other activity measurement. This is a simple, do-it-yourself project that can be done by anyone with an interest in crafts or electronics! Don’t worry, no experience with circuits is necessary for this project! It’s as simple as connecting wires from one place to another. 
![](https://cdn.instructables.com/FPL/Q1ZE/I6RSJ0RC/FPLQ1ZEI6RSJ0RC.LARGE.jpg?auto=webp&width=393)
This gesture controlled wristband is powered by an Arduino compatible microcontroller.
Our microcontroller for this project is Adafruit’s Flora microcontroller. This microcontroller comes with an onboard power switch and a protected power supply, which we can connect with our lithium ion 3.7 volt battery. It uses a 32u4 microprocessor that has a built-in USB port, which can act like keyboard and other input devices by just connecting its USB connector to computer. This microcontroller can easily be used to design innovative
wearable gadgets. It’s pre-programmed but the usb connector can be used to reprogram the board when needed.


components:
1.32u4 Microcontroller – Arduino compatible
2.pixel ring
3.Accelerometer –motion sensor
4.JST connector 
5.Lithium ion battery 3.7v
6.Velcro strips
7.Push pins
8.30 gauge wire – stainless steel thread
9.Foam – for wristband
10.Wire strippers
11.Alligator clips
12.Scissors


components with Mechanism:
1.32u4 Microcontroller – Arduino compatible
2.pixel ring
3.Accelerometer –motion sensor
4.JST connector 
5.Lithium ion battery 3.7v
6.Velcro strips
7.Push pins
8.30 gauge wire – stainless steel thread
9.Foam – for wristband
10.Wire strippers
11.Alligator clips
12.Scissors



###8 Gestured Controlled Boat
Rowing a boat over a distance has always been a stessful job .so solution to this is the gesture controlled boat.So basically ul have to connect ur motors to the motor driver and the motor driver input pins(the 4 pins at the top-usually labeled Signal In 11,12,13,14) to the decoder/receiver pins D8,9,10,11...and of course, do not forget to insert ur Rx rf module into the suitable female BRT heads of your decoder board(same goes with the Tx....give VCC and GND from motor driver to the decoder...this is ur set up on ur bot...no other board needs to go onto ur bot(apart from these two) for ur wireless magneto)The mcu(microcontroller) along with the encoder/transmitter will go on ur hand, with the accelerometer of course. U can use a programmer to program ur mcu...so the connections are thus: as per ur code, connect pins PB0,1,2,3(or whatever uv initialised in ur code) to ur encoder pins A10,11,12,14...make sure that the connections u make from the mcu to ur encoder have the exact pin configuration as that of ur motor driver to ur decoder, simple reason being that the encoder and decoder will basically act as the bridge between mcu and motor driver to make ur bot wireless. Had the encoder-decoder not been there, ud have directly connected the motor driver input pins into the mcu output pins in the same pattern of pin...to understand this better, if uv connected pin nos 11,12,13,14 of the motor driver to d8,9,10,11 of ur decoder, then connect pin PB0,1,2,3 of ur mcu to ur pins A10,11,12,13 of ur encoder(iv coded pinsPB0,1,2,3 as my output pins)...supply VCC and GND to the encoder from the mcu...as per the code, connect Pins PC0,1 to ur accelerometer's X and Y pins respectively...connect sleep and 5V of accelerometer to VCC of MCU, gnd of accelerometer to gnd of MCU... 
That's it!! Ur hardware is ready...

Components:
1.Microcontroller-Iv used AVR atmega 8
2.Programmer-ie if ur mcu demands it!!!
3.L293D motor driver board
4.RF module-433MHz use 4GHz
5.Analogue accelerometer ,MMA7361 
6.HT12E board
7.HT12D
8.Motors,wheels,chassis,castor wheel
9.female to female wires
 
components with Mechanism:
1.Microcontroller-Iv used AVR atmega 8
2.Programmer-ie if ur mcu demands it!!!
3.L293D motor driver board
4.RF module-433MHz use 4GHz
5.Analogue accelerometer ,MMA7361 
6.HT12E board
7.HT12D
8.Motors,wheels,chassis,castor wheel
9.female to female wires
 


hand gesture control
![](https://www.electronicshub.org/wp-content/uploads/2015/12/Hand-Gesture-Controlled-Robot-Image-7.jpg)

### References
1. https://www.hackster.io/mayooghgirish/hand-gesture-controlled-robot-4d7587
2. http://www.pjrc.com/teensy/td_libs_VirtualWire.htm.
4. http://www.electronicshub.org/hand-gesture-controlled-robot
5. https://www.instructables.com/id/Gesture-controlled-robot-using-Arduino
7. https://www.hubertvesterhonda.com/blogs/1336/4-chassis-details-know/
6. https://en.wikipedia.org/wiki/Jump_wire
7. https://www.electricaleasy.com/2014/01/basic-working-of-dc-motor.html
8. https://www.bbc.com/bitesize/clips/z7ys34j
9. http://www.parcph.org/accDef.aspx
10. https://www.arduino.cc/en/Guide/Introduction
11. https://www.researchgate.net/publication/265425730_GESTURE_CONTROLLED_ROBOT_FOR_MILITARY_PURPOSE
12. https://www.online-sciences.com/robotics/unmanned-ground-vehicle-ugv-advantages-and-disadvantages/
13. https://create.arduino.cc/projecthub/products/buy/41?s=BAhJIhYzMTI4NyxCYXNlQXJ0aWNsZQY6BkVG%0A
14. 3.https://www.newark.com/adafruit-industries/181/standard-lcd-16x2-extras-white/dp/53W5770?COM=ref_hackster
15. https://www.newark.com/adafruit-industries/181/standard-lcd-16x2-extras-white/dp/53W5770?COM=ref_hackster
16. 4.https://www.newark.com/multicomp/mcmf0w4ff4751a50/metal-film-resistor-4-75kohm-250mw/dp/58K3862?COM=ref_hackster
17. https://create.arduino.cc/projecthub/products/buy/45?s=BAhJIhYzMTI4NyxCYXNlQXJ0aWNsZQY6BkVG%0A
18. https://www.petervis.com/electronics/Standard_Resistor_Values/1K0.html





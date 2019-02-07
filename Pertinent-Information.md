 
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

 Everyone wishes to control everything  sitting in one  chair and controlling things.In this project, we will design a simple  Gesture Controlled Robot using Arduino. Technically this robot responds to gestures.A gesture controlled robot is controlled by using gestures in place of any other method like buttons or joystick. Here one only needs to move hand to control the robot.
Gesture control is very helpful for handicapped and physically disabled people to achieve certain tasks,such as driving a vehicle.Gestures can be used to control interactions for entertainment purposes such as gaming to make the  player's experience more interactive.  

![](https://www.elementzonline.com/image/cache/catalog/data/Projects/RF%20flex/rfflex-500x500.JPG)

## Existing Solutions:  
## 1. Gesture controlled wheel chair
In case a person is unable to move the wheelchair even with joystick or voice command, an alternative is gesture-controlled wheelchair. The wheelchair moves as per user’s finger gestures. 
The gesture signals are fed to ATmega32 microcontroller, which processes the information to control four DC motors in order to move the wheelchair in any desired direction.Flex sensors are widely used to convert finger gestures into equivalent electrical signals. These are actually variable resistors, whose resistance changes when these are bent in either direction. This change in resistance is converted into an equivalent voltage, which can be used for further processing. Major building blocks of the system are flex sensors, microcontroller ATmega32, motor driver L293D, DC motors, LCD display and LED indicators.

![](https://electronicsforu.com/wp-contents/uploads/2018/05/Authors-prototype-including-sensor-arrangement-attached-to-a-hand-glove-332x500.jpg)

### Components:
1. Flex sensor
2. ATmega34 microcontroller
3. LCD   
4. DC motors 
5. LED indicators

### Components with mechanism
|Sl|electrical              |mechanical|mechanism and working            | Application                                   |
|--|------------------------|--------- |---------------------------------|-----------------------------------------------|
|1 | Flex sensor            |          |variable resistor                |converts finger gestures into analogue voltages|             
|2 |ATmega34 microcontroller|          |used as an embedded system       |move the wheelchair in the desired direction   |   
|3 |LCD                     |          |displays screen by blocking light|displays messages                              |
|4 |                        |DC motors |electrical to mechanical energy  |move the wheelchair in 4 directions            |      
|5 |LED indicators          |          |emits light when activated       |indicate the wheelchair’s direction of movement|


## 2. Hand Gesture Controlled Appliance Switch
Every one of us felt an electric shock in our lifetime.In this we are using photo resistor, LM741 Op-Amp ,4017 IC. When you take your hand over the photo resistor while the switch is off, it will turn the appliance on. For the second time, when you take your hand over the photo resistor again, it will toggle the switch and switch off the appliance. This change in voltage is sensed by LM741 Op-Amp and this will in turn control 4017 IC output which is connected to the AC light through relay module. So, each time we move our hand over the LDR, the intensity of light drops and it will either switch on or off the AC load.

![](https://www.electronicshub.org/wp-content/uploads/2015/12/Hand-Gesture-Controlled-Robot-Image-7.jpg)

### Components:
1. Arduino mega 2560
2. IR sensor
3. channel relay 
4. DC motor
5. Potentiometer 10K
6. Breadboard
7. jumper wires 
8. LED
9. DC Motor
10. Motor driver L293D
11. 4017 IC
12. LM741 Op-amp


### Components with mechanism
|Sl|Electrical        |Mechanical        |Mechanism and Working principle |Application|
|--|------------------|------------------|--------------------------------|------------|
|1 |Arduino mega 2560 |                  |receive and send information|reads the data|
|2 |IR sensor         |                  |sense near by objects|capture intensity of physical activity|
|3 |channel relay     |                  |works on electromagnetic attraction|transmit the signals to the receiver|
|4 |Breadboard        |                  |construction base|making temporary circuits and prototyping |
|5 |Op-amp            |                  |performs various operations|sense the change in voltage|
|6 |                  |Motor Driver L293D|control 2 DC motor|allows DC motor to drive on either direction|
|7 |jumper wires      |                  |connect components|interconnect the components of the breadboard|  
|8 |                  | DC Motors        |Electrical energy to mechanical energy|for the switch|
|9 |9 Volt Battery    |                  |chemical to electrical energy|source of energy to drive the motor|
|10.|Potentiometer    |                  |provides variable resistance|in the regulator|
|11.|LED              |                  |emits light when current flows|emits light when activated |
|12.|4017 IC          |                  |collection of electronic components||


## 3. Unmanned ground vehicle(UGV)
The aim of this mode is to enable gesture functioning of the unmanned ground vehicle without base station assistance. To accomplish this operation,  hand gesture commands need  to be  acquired  using  inertial  measurement  unit  and  then  be transferred wireless using zigbee technology.Unmanned robotics can learn or gain new capabilities without outside assistance . It can adjust the strategies based on the surroundings . It can adapt to the surroundings without outside assistance and it can develop the sense of ethics regarding mission goals .The technology programmed into the unmanned robotics then it allows the soldier to spot out the enemies on the patrol or waiting to ambush our soldiers.

![](https://www.online-sciences.com/wp-content/uploads/2016/08/Unmanned-ground-vehicle-1.jpg)

###  Components:
 1. Arduino Microcontroller
 2. Servo motor
 3. DC Motor 
 4. Inertial Measurement unit(IMU)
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

### Components with mechanism
|Sl|electrical  |          mechanical |mechanism and working            | Application                          |
|--|-------------------------|-----------|---------------------------------|-------------------------|
|1 |Microcontroller  |           |receive information|Feds information to the Dc motor|             
|2 |                         |Servo motor|push or rotate an object with great precision |control the turn of the UGV |   
|3 |                         |DC Motor   |electrical to mechanical energy| for  the  UGV movement|
|4 |IMU                      |           |detecting linear acceleration|tracks the orientation of the hand used|      
|5 |Zigbee Radio Modem       |           |converts data|provide  wireless  data transfer for auto mode|
|6 |78XX ICS                 |           |detect motion|used  in the  obstacle avoidance  mechanism|
|7 |Arduino mega 2560 |                  |receive and send information|reads the data|
|8 |Module GPS Receiver      |           |used for navigation|for  obtaining  location  co-ordinates|
|9|Lithium Polymer Battery   |           |converts chemical to electrical energy|power soucre|
|10|Webcam                   |           |captures videos|provides the video required for UGV vision|
|11|Nickel-Cadmium Battery   |           |converts chemical to electrical energy|powering up different components|

## 4. Gesture  Controlled Mouse
AIR Mouse is also called gesture-controlled mouse and it works based on hand gesture. In this project an accelerometer is used for measuring the tilt of hand in X and Y direction and moves the cursor according the tilt.
In the project two types of circuit are used, one is the transmitter circuit and other is the receiver circuit. Transmitter circuit makes use of MPU6050 series of accelerometer, which is connected to Arduino through I2C communication. The data is transferred to receiver Circuit using RF module, ASK433. Two switches are also used in transmitter circuit to work as Left Click and Right Click.
In the receiver side an Arduino Leonardo is used. The purpose of using Arduino Leonardo is that it supports HID (Human Interface Device). HID allows us to control the mouse and Keyboard of our PC or Laptop.

![](http://www.circuitstoday.com/wp-content/uploads/2017/11/Air-Mouse-Circuit-Using-Arduino-Accelerometer.jpg)

### Components:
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


### Components with mechanism
|Sl|electrical          |mechanical|mechanism and working                           | Application               |
|--|--------------------|----------|------------------------------------------------|---------------------------|
|1|Arduino Leonardo     |          | Supports HID  |controls mouse and keyboard|
|2|Arduino Nano	        |          |receive and send information     |receives the data from accelerometer|                          
|3|Accelerometer MPU6050|	   |connected to interrupt pin of Arduino|supports IC communication|
|4|RF Module ASK433     |          |transmit and/or receive radio signals|transfer data to receiver circuit|                                         
|5|Switch Momentary     |          |used in the power line of RF Receiver|used for ON/OFF of the RF Receiver|
|6|Switch DPDT          |          |separate two circuits electrically |used to Enable/Disable the mouse|
|7|Resistance 10K	|          |control flow of current|offers resistance|
|8|Battery 9 Volt       |          |chemical to electrical energy|powering up different components|
|9|USB Cable            |          |connects the mouse to device|connects the mouse to device|





## 5.Smartphone Controlled Arduino 4WD Robot Car
This is a smartphone-controlled Arduino 4WD robot car or Bluetooth Arduino robot. It can move forward and backward, left and right, change its speed, turn on / off front and back lights and also it can horn.Cause everyone are so fascinated about the gesture.So it has become a new technological trend in the 21st century.

![](https://hackster.imgix.net/uploads/attachments/308603/zastavka_xqhMD0RmIi.jpg?auto=compress%2Cformat&w=900&h=675&fit=min)

### Components:
1. Arduino Uno R3 Board 
2. DC Motor
3. Motor Driver L298N  
4. Bluetooth module HC-06 
5. Li-ion battery 18650 
6. lEDs + resistors 220 Ohm 
7. buzzers
8. Chassi and  Wheels

### Components and their mechanism
|S1    |electrical         |mechanical     |Mechanism and Working                           |Applications  |
|------|-------------------|---------------|------------------------------------------------|-------------------------|                                          
|1    |Arduino Uno R3 Board               |receives and send information                   |activates the motor      |
|2    |                    | DC Motor |DC motor activates the car wheels               |It helps to move vehicle |
|3    ||Motor Driver L298N                 |low-current control signal into a higher-current|Used in automobile       |                              
|4    |Bluetooth module HC-06 |            |Connects the devices                            |Wireless connection      |
|5    |Li-ion battery 18650  |             |Activates the battery                           |Used to start the device |           
|6    |lEDs + resistors 220 Ohm |          | Electroluminescence                            |Electronics devices      |
|7    |buzzers           |                 |Audio signalling                                |Security                 |
|8    |Chassi and Wheels|provides framework|basic support and helps in movement|

## 6.Gesture Controlled Watchband
This project is a form of wearable electronic gadget that could be easily be used for personal use while working out or other activity measurement.  It’s as simple as connecting wires from one place to another. This gesture controlled wristband is powered by an Arduino compatible microcontroller. It uses a 32u4 microprocessor that has a built-in USB port, which can act like keyboard and other input devices by just connecting its USB connector to computer. This microcontroller can easily be used to design innovative wearable gadgets. It’s preprogrammed but the USB connector can be used to reprogram the board when needed.
In order to understand the principle of operation of Hand Gesture Controlled watchband, let us divide the project into three parts.
The first part is getting data from the MPU6050 Accelerometer  by the Arduino. The Arduino continuously acquires data from the MPU6050 and based on the predefined parameters, it sends a data to the RF Transmitter.
The second part of the project is the Wireless Communication between the RF Transmitter and RF Receiver. The RF Transmitter, upon receiving data from Arduino , transmits it through the RF Communication to the RF Receiver.
Finally, the third part of the project is decoding the Data received by the RF Receiver and sending appropriate signals to the Motor Driver IC, which will activate the Wheel Motors of the Robot.          
At the receiver end we have used RF receiver to receive data and then applied to HT12D decoder. This decoder IC converts received serial data to parallel and then read by using arduino. Based on the finger gestures the digital wrist watch functions and responds to gestures.

![](https://cdn.instructables.com/FPL/Q1ZE/I6RSJ0RC/FPLQ1ZEI6RSJ0RC.LARGE.jpg?auto=webp&width=393)

### Components:
1. 32u4 Microcontroller – Arduino compatible
2. pixel ring
3. Accelerometer 
4. JST connector 
5.Arduino Nano         
6. 434MHz RF Transmitter
7. HT-12E Encoder IC    
8. MPU6050 Accelerometer
9. Resistor||c
10. Lithium ion battery 3.7 V


### Components with Mechanism:
|sl|electrical              |mechanical|mechanism and working|applications|
|--|------------------------|----------|---------------------|------------|
|1| 32u4 Microcontroller    ||receive and send information|receives  signals and performs movement|
|2| Accelerometer           ||connected to interrupt pin of Arduino|supports the watch|
|3| JST connector           ||connect the components|connect the components|
|4| Lithium ion battery 3.7v||power source|power for the watch|
|1|Arduino Nano          ||receive and send information     |receives the data from accelerometer|
|2| 434MHz RF Transmitter||helps in communication|transmits the data to receiver|
|3| HT-12E Encoder IC    ||converts the 4-bit parallel data into serial data|transmit over RF link| 
|4| MPU6050 Accelerometer||connected to interrupt pin of Arduino|supports IC communication|
|5| Resistor||control flow of current|offers resistance|

## 7. Gestured Controlled Boat
Rowing a boat over a distance has always been a stressful job .So solution to this is the gesture controlled boat.The first part is getting data from the MPU6050 Accelerometer  by the Arduino. The Arduino continuously acquires data from the MPU6050 and based on the predefined parameters, it sends a data to the RF Transmitter.
The second part of the project is the Wireless Communication between the RF Transmitter and RF Receiver. The RF Transmitter, upon receiving data from Arduino , transmits it through the RF Communication to the RF Receiver.
Finally, the third part of the project is decoding the Data received by the RF Receiver and sending appropriate signals to the Motor Driver IC, which will activate the Wheel Motors of the Robot.          
At the receiver end we have used RF receiver to receive data and then applied to HT12D decoder. This decoder IC converts received serial data to parallel and then read by using arduino. The motors then activate the fan and drives the boat ahead in a particular direction.

![](https://tse3.mm.bing.net/th?id=OIP.ZZCd4hjWADNoofPgKliotQHaDe&pid=15.1&P=0&w=348&h=164) 

### Components:
1. Microcontroller
2. L293D motor driver 
3. RF module-433MHz
4. Analogue accelerometer  
5. HT12E board
6. Motors
7. chassi and wheels
8. female to female wires
 
### Components with Mechanism:
|sl|electrical|mechanical|mechanism and working|applications|
|--|----------|----------|---------------------|------------|
|1| Microcontroller       ||receive and send information|receives  signals and performs movement|
|2|                       |L293D motor driver|control 2 DC motor|allows DC motor to drive on either direction|
|3| RF module-433MHz      ||control DC motor|allows DC motor to drive on either direction|
|4| Analogue accelerometer||connected to interrupt pin of Arduino|supports the boat| 
|5| HT12E board           ||components are connected|supports the components|
|6|                       |motors|electrical to mechanical energy| for  the  UGV movement|
|7| chassi and wheels     ||supports the entire system|helps in movement|
|8| female to female wires||connect components together|connect components together|
 

## 8.Hand Gesture-Controlled robot 
Technically this robot is controlled by the tilt of the hand.A gesture controlled robot is controlled by using hand in place of any other method like buttons or joystick. Here one only needs to move hand to control the robot.

![](https://i.ytimg.com/vi/rejZmqRrKMc/maxresdefault.jpg)

### Components
1. Arduino Nano
2. 434MHz RF Transmitter
3. HT-12E Encoder IC
4. MPU6050 Accelerometer/Gyroscope Sensor
5. Resistor(750kΩ, 33KΩ,330KΩ)
6. L293D Motor Driver IC
7. HT-12D Decoder IC
8. 434 MHz RF Receiver
9. LED
10. Geared Motors with Wheels
11. Robot Chassis

### Components with mechanism
|sl|electrical           |mechanical|mechanism and working|application|
|--|---------------------|----------|---------------------|-----------|
|1|Arduino Nano          ||receive and send information     |receives the data from accelerometer|
|2| 434MHz RF Transmitter||helps in communication|transmits the data to receiver|
|3| HT-12E Encoder IC    ||converts the 4-bit parallel data into serial data|transmit over RF link| 
|4| MPU6050 Accelerometer||connected to interrupt pin of Arduino|supports IC communication|
|5| Resistor||control flow of current|offers resistance|
|6| L293D Motor Driver IC||provide the necessary current for the motor|activate the Wheel Motors of the Robot|
|7| HT-12D Decoder IC||converts the serial data into parallel data|used to drive the motors|
|8| 434 MHz RF Receiver||helps in communication|recieves the data from transmitter|
|9| LED||emits light when current flows| indicate a valid data transmission|
|10|geared motor with Wheels||helps in movement|movement of the robot|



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





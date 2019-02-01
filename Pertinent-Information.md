 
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

![](https://electronicsforu.com/wp-contents/uploads/2018/05/Authors-prototype-including-sensor-arrangement-attached-to-a-hand-glove-332x500.jpg)

|Sl|electrical              |mechanical|mechanism and working            | Application                                   |
|--|------------------------|--------- |---------------------------------|-----------------------------------------------|
|1 | Flex sensor            |          |variable resistor                |converts finger gestures into analogue voltages|             
|2 |ATmega34 microcontroller|          |used as an embedded system       |move the wheelchair in the desired direction   |   
|3 |LCD                     |          |displays screen by blocking light|displays messages                              |
|4 |                        |DC motors |electrical to mechanical energy  |move the wheelchair in 4 directions            |      
|5 |LED indicators          |          |emits light when activated       |indicate the wheelchair’s direction of movement|


### 2. Hand Gesture Controlled Appliance Switch
Every one of us felt an electric shock in our lifetime.In this we are using photo resistor, LM741 Op-Amp IC and 4017 decade counter. When you take your hand over the photo resistor while the switch is off, it will turn the appliance on. For the second time, when you take your hand over the photoresistor again, it will toggle the switch and switch off the appliance. This change in voltage is sensed by LM741 Op-Amp and this will in turn control 4017 IC output which is connected to the AC light through relay module. So, each time we move our hand over the LDR, the intensity of light drops and it will either switch on or off the AC load.

## Components:
1. Arduino mega 2560
2. IR sensor
3. 2 channel relay 
4. 60 RPM DC motor
5. Potentiometer 10K
6. Breadboard
7. jumper wires 
8. Led 
9. Toy servo SG90
10.Stepper motor 28BYJ48
11.Stepper motor driver ULN 2003
12.12V 2A adapter
13.7805 IC
14.Resistor box.

![](https://www.electronicshub.org/wp-content/uploads/2015/12/Hand-Gesture-Controlled-Robot-Image-7.jpg)

## Components and their mechanism
|S1 no.|Components            |Mechanism and Working principle                                            |
|------|----------------------|---------------------------------------------------------------------------|
|1.    | Arduino mega 2560    |activates the motor                                                        |
|2.    | IR sensor            |ability to capture intensity of physical activity and attached belt clip   |
|3.    |2 channel relay       | used to transmit the signals to the receiver                              |
|4.    |Breadboard            |  these are used for making temporary circuits and prototyping             |
|5.    |Chassis and wheels    | Provides basic framework to your robot                                    |
|6.    |Motor Driver L293D    |allows DC motor to drive on either direction                               |
|7.    |jumper wires          | Used to interconnect the components of the breadboard with other equipment|  
|8.    | 2 DC Motors          | used to convert Electrical energy into mechanical energy                  |
|9.    |9 Volt Battery        | provides source of energy to drive the motor                              |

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
|1 |Arduino Microcontroller  |           |||             
|2 |                         |Servo motor| |control the direction turn of  the UGV |   
|3 |                         |DC Motor   || for  the  UGV movement|
|4 |IMU                      |           ||move the wheelchair in 4 directions            |      
|5 |Zigbee Radio Modem       |           |||
|6 |78XX ICS                 |           |
|7 |Electromagnetic Compass  |           | 
|8 |Module GPS Receiver      |           |
|9 |H-Bridge                 |           |
|10|Lithium Polymer Battery  |           | 
|11|FTDI Chip                |           |
|12|Webcam                   |           |
|13|2X Relay Board IR sensors|           |
|14|Nickel-Cadmium Battery   |           |


Ni-Cd  battery: Used  for  powering up  the Control Unit, Zigbee and the IMU.
DC  motor:  These  are  used  mainly 
Webcam: An image acquiring device which provides the video required for UGV vision. 

Li-PO  Battery  and  voltage  regulator:  the  power source  supplying  the  entire  UGV  with  voltage regulation to provide optimum power ratings.
Wireless  modem:  Zigbee  to  provide  wireless  data trans-fer for auto mode.
Compass:  To  acquire  the  direction  to  which  the UGV is facing. 
IMU: An inertial measurement unit which tracks the orientation of the hand used for hand Gesture control (ArmCon mode).
IR  sensors: Infra-red  Sensors used  in the  obstacle avoidance  mechanism  incorporated  into  the autonomous mode.
GPS  Unit:  A  navigation  system  used  in  the autonomous  mode  for  obtaining  location  co-ordinates. 
Control  Unit:  It’s the  Arduino  microcontroller which  receives  signals  from  the  user  and  other sensors and performs tasks such as turret movement and UGV movement. 


   ## Observations

## Cost table
|S1 no.|Components            |Source Link             | Cost|
|------|----------------------|------------------------|-----|
|1.    | Arduino mega 2560    |                        |     |
|2.    |  IR sensor           |                        |     |
|3.    |433 MHz RF transmitter|                        |     |
|4.    |Breadboard            |                        |     |
|5.    |Chassis and wheels    |                        |     |
|6.    |Motor Driver L293D    |                        |     |
|7.    |jumper wires          |                        |     |     
|8.    | 2 DC Motors          |                        |     |
|9.    |9 Volt Battery        |                        |     | 
|      |  TOTAL               |                        |     |

### References
1. https://www.hackster.io/mayooghgirish/hand-gesture-controlled-robot-4d7587
2. http://www.pjrc.com/teensy/td_libs_VirtualWire.htm..
3. http://www.circuitdigest.com/microcontroller-projects/accelerometer-based-hand-gesture-controlled-robot-using-arduino
4. http://www.electronicshub.org/hand-gesture-controlled-robot
5. https://www.instructables.com/id/Gesture-controlled-robot-using-Arduino
6. https://www.quora.com/What-are-the-applications-of-accelerometer-based-gesture-controlled-robot/answer/Prathik-Gurudatt?ch=3&share=026c4fbd&srid=tDq0f
7. https://www.hubertvesterhonda.com/blogs/1336/4-chassis-details-know/
8. https://en.wikipedia.org/wiki/Jump_wire
9. https://www.electricaleasy.com/2014/01/basic-working-of-dc-motor.html
10. https://www.bbc.com/bitesize/clips/z7ys34j
11. http://www.parcph.org/accDef.aspx
12. https://www.arduino.cc/en/Guide/Introduction


 



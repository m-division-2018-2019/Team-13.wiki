 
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
### Gesture controlled wheel chair
In case a person is unable to move the wheelchair even with joystick or voice command, an alternative is gesture-controlled wheelchair. The wheelchair moves as per user’s finger gestures. 
The gesture signals are fed to ATmega32 microcontroller, which processes the information to control four DC motors in order to move the wheelchair in any desired direction.Flex sensors are widely used to convert finger gestures into equivalent electrical signals. These are actually variable resistors, whose resistance changes when these are bent in either direction. This change in resistance is converted into an equivalent voltage, which can be used for further processing. Major building blocks of the system are flex sensors, microcontroller ATmega32, motor driver L293D, DC motors, LCD display and LED indicators.
ADVANTAGES It is easy to design and manufacture as all the components are easily available. It is portable and hence can be placed anywhere. It has low cost of manufacturing .Power consumption is less.
9. DISADVANTAGES If power supply fails system won’t work ,Failure of device/components may have dire consequences, fatal accidents can occur.
![](https://electronicsforu.com/wp-contents/uploads/2018/05/Authors-prototype-including-sensor-arrangement-attached-to-a-hand-glove-332x500.jpg)

|Sl  |   components          |mechanism and working | Application|
|no. |electrical|mechanical|

| |-----------|---------------------|---------|----------|
|1| Flex sensor| |variable resistor| converts finger gestures into analogue voltages |             
|2| ATmega32 microcontroller| used as an embedded system| |  move the wheelchair in the desired direction |   
|3|LCD | | displays screen by blocking light   |displays messages |
|4||DC motors|converts electrical energy into mechanical energy |The 4 DC motors move the wheelchair in 4 directions|
|5|LED indicators||emits light when activated|indicate the wheelchair’s direction of movement|



### Hand Gesture Controlled Appliance Switch
Every one of us felt an electric shock in our lifetime.In this we are using photoresistor, LM741 Op-Amp IC and 4017 decade counter. When you take your hand over the photoresistor while the switch is off, it will turn the appliance on. For the second time, when you take your hand over the photoresistor again, it will toggle the switch and switch off the appliance. This change in voltage is sensed by LM741 Op-Amp and this will in turn control 4017 IC output which is connected to the AC light through relay module. So, each time we move our hand over the LDR, the intensity of light drops and it will either switch on or off the AC load.




Components:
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


 



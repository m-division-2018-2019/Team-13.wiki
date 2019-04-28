# Sub-System Name-Motional Unit

## Fabrication Plan
   Sheet metal bending was done on the sheet for making the chassis. Holes were drilled on the sheet metal to fit the clamps and motor of 60 rpm were fixed.

## Interaction Aspects Details
There is data interaction between controlling and motional subsystems. And spatial interaction between wheels motors and chassis.

## Program

int en1=2;

int en2=3;

int in1=4;

int in2=5;

int in3=6;

int in4=7;

void setup() {

  

pinMode(en1,OUTPUT);

pinMode(en2,OUTPUT);

pinMode(in1,OUTPUT);

pinMode(in2,OUTPUT);

pinMode(in3,OUTPUT);

pinMode(in4,OUTPUT);

}



void loop() {

  

digitalWrite(en1,HIGH);

digitalWrite(en2,HIGH);

digitalWrite(in1,HIGH);

digitalWrite(in2,LOW);

digitalWrite(in3,HIGH);

digitalWrite(in4,LOW);

delay(2000);

digitalWrite(en1,HIGH);

digitalWrite(en2,HIGH);

digitalWrite(in1,LOW);

digitalWrite(in2,HIGH);

digitalWrite(in3,LOW);

digitalWrite(in4,HIGH);

delay(2000);

digitalWrite(en1,HIGH);

digitalWrite(en2,HIGH);

digitalWrite(in1,HIGH);

digitalWrite(in2,LOW);

digitalWrite(in3,LOW);

digitalWrite(in4,HIGH);

delay(3000);



digitalWrite(en1,HIGH);

digitalWrite(en2,HIGH);

digitalWrite(in1,LOW);

digitalWrite(in2,HIGH);

digitalWrite(in3,HIGH);

digitalWrite(in4,LOW);

delay(3000);

}
## Built Sub System Photo
### Virtual

![](https://user-images.githubusercontent.com/47136371/56452886-95511600-6355-11e9-9f87-b76ce93d3c3d.jpeg)

### Physical

![](https://user-images.githubusercontent.com/47136371/56452907-40fa6600-6356-11e9-81b2-2c4746a3c0a7.jpeg)


# TESTING PHASE

## Functionality Test Report

The robot moves left,forward,backward,right through hand gestures using Bluetooth. It was submitted on 25th March 2019.
# Sub-System Name-Defensing 

## Fabrication Plan
For the spokes we used the grinding operation of screws . And for the shield and wedge we did sheet metal bending. Holes were drilled on both chassis ,shield and wedge so that we could fix it to the chassis. Laser cutting of acrylic sheet was done for the cam mechanism.

## Interaction Aspects Details
There is spatial interaction between motional and defensing subsystems.

## Program

#include <Servo.h>

Servo myservo1;

int pos1=0;

int en1=2;

int en2=3;

int in1=4;

int in2=5;

int in3=6;

int in4=7;

int in5=49;

int in6=51;

int in7=52;

int in8=53;

void forward()

{

    digitalWrite(en1,HIGH);

    digitalWrite(en2,HIGH);

    digitalWrite(in1,HIGH);

    digitalWrite(in2,LOW);

    digitalWrite(in3,HIGH);

    digitalWrite(in4,LOW);

    

}

void backward()

{

    digitalWrite(en1,HIGH);

    digitalWrite(en2,HIGH);

    digitalWrite(in1,LOW);

    digitalWrite(in2,HIGH);

    digitalWrite(in3,LOW);

    digitalWrite(in4,HIGH);

   

}

void left()

{

    digitalWrite(en1,HIGH);

    digitalWrite(en2,HIGH);

    digitalWrite(in1,HIGH);

    digitalWrite(in2,LOW);

    digitalWrite(in3,LOW);

    digitalWrite(in4,HIGH);

    

}

void right()

{

    digitalWrite(en1,HIGH);

    digitalWrite(en2,HIGH);

    digitalWrite(in1,LOW);

    digitalWrite(in2,HIGH);

    digitalWrite(in3,HIGH);

    digitalWrite(in4,LOW);

    

}



void stop()

{

    digitalWrite(en1,LOW);

    digitalWrite(en2,LOW);

    digitalWrite(in1,LOW);

    digitalWrite(in2,LOW);

    digitalWrite(in3,LOW);

    digitalWrite(in4,LOW);

   

}

void up()

{

     for (pos1 = 0; pos1 <= 30; pos1 += 1) 

{ 

    myservo1.write(pos1);

    delay(10);
 
}

}

void down()

{

    for (pos1 = 30; pos1 >= 0; pos1 -= 1) 
{ 

    myservo1.write(pos1);              

    delay(10);                      

 }

}



void setup()

{

    myservo1.attach(11);

    myservo1.write(pos1);

    Serial.begin(9600);

    pinMode(en1,OUTPUT);

    pinMode(en2,OUTPUT);

    pinMode(in1,OUTPUT);

    pinMode(in2,OUTPUT);

    pinMode(in3,OUTPUT);

    pinMode(in4,OUTPUT);
    
    pinMode(in5,OUTPUT);

    pinMode(in6,OUTPUT);
    
    pinMode(in7,OUTPUT);

    pinMode(in8,OUTPUT);

}

void loop()

{

    digitalWrite(in5,HIGH);

    digitalWrite(in6,LOW);

    digitalWrite(in7,HIGH);

    digitalWrite(in8,LOW);

    delay(1000);

    char data;

    while(Serial.available())

    {

        char data=Serial.read();

        if(data=='F')


        {

            Serial.println("FORWARD");

            forward();

         }

        else if(data=='B')

        {

            Serial.println("BACKWARD");

            backward();

        }

        else if (data=='R')

        {

            Serial.println("RIGHT");

            right();

        }


        else if (data=='L')

        {Serial.println("LEFT");

            left();

            }

  

        else if(data=='S')

          { Serial.println("STOP");

            stop();


          } 

          else if(data=='X')

          {

             Serial.println("ARM UPWARDS");

             up();


          }

          else if(data=='x')

          {

            Serial.println("ARM DOWNWARDS");

            down();

          }

       }

}

## Built Sub System Photo

### Virtual

### 1.Wedge

![](https://user-images.githubusercontent.com/47136676/54141989-bec07d00-444c-11e9-904e-14aba654db1e.png)

### 2.Shield

![](https://user-images.githubusercontent.com/47136676/54125808-07b40980-442c-11e9-92ff-cf7807f9cc48.png)

### 3.Spokes

![](https://user-images.githubusercontent.com/47136676/54125906-48ac1e00-442c-11e9-9028-c5d99e236252.png)


## Physical
### 1.Spokes

![](https://user-images.githubusercontent.com/47136371/57356922-501f4780-718f-11e9-8f9f-9654f44b53bc.jpeg)

### 2.Wedge

![](https://user-images.githubusercontent.com/47136371/57357019-852b9a00-718f-11e9-89f2-f616963f93e5.jpeg)

### 3.Shield

![](https://user-images.githubusercontent.com/47136371/57357053-9d9bb480-718f-11e9-8503-729f992c0a84.jpeg)


## Functionality Test Report
The spokes move in and out through cam mechanism. The shield and wedge defend the robot from the opponents. It was submitted on 7th April 2019.


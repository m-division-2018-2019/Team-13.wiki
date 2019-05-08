# Sub-System Name-Attacking 

## Fabrication Plan
laser cutting of acrylic sheet was done to build the arm and blade is used as the spinner. the spinner is connected to 500rpm motor. And the fixed with chassis using motor clamps. The arm is connected to the servo motor and controlled via Bluetooth.

## Interaction Aspects Details
There is data interaction between controlling and attacking subsystems. And spatial interaction between the motional and attacking subsystems.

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


}

void loop()

{

    digitalWrite(in5,HIGH);

    digitalWrite(in6,LOW);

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

![](https://user-images.githubusercontent.com/47136676/54126073-b35d5980-442c-11e9-8d1b-1edb76919e24.png)

### Physical

![](https://user-images.githubusercontent.com/47136371/56453130-c7b14200-635a-11e9-9680-cd1b461822dc.jpeg)

## Functionality Test Report
Through the mobile app via Bluetooth module we are able to control the movement of the arm. The arm moves up and down at angle of 45 degree. It was submitted on 3rd april 2019.


# Sub-System name- Controlling 

## Fabrication Plan
Through an mobile application we can control the movement of the robot using the Bluetooth module.

## Interaction Aspect Details
There is data interaction between motional,controlling and attacking subsystems.

## Program

int en1=2;

int en2=3;

int in1=4;

int in2=5;

int in3=6;

int in4=7;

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



void setup()

{

 

    Serial.begin(9600);

    pinMode(en1,OUTPUT);

    pinMode(en2,OUTPUT);

    pinMode(in1,OUTPUT);

    pinMode(in2,OUTPUT);

    pinMode(in3,OUTPUT);

    pinMode(in4,OUTPUT);

}

void loop()

{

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

        {
            Serial.println("LEFT");

            left();

            }

        else if(data=='S')

          { 

          Serial.println("STOP");

            stop();

          } 

     }

}

## Built Sub System Photo 

![](https://user-images.githubusercontent.com/47136371/56452975-8ec39e00-6357-11e9-978e-5e4230f800af.jpeg)

## Functionality Report
Through the hand gestures we are able to move the robot in forward,backward,right,and left using the mobile app. It was submitted on 28th march 2019.
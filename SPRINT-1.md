# BUILDING PHASE
## Sub-System Name-Motional Unit

## Fabrication Plan

## Interaction Aspects Details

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
### Virtual

![](https://user-images.githubusercontent.com/47136371/56452886-95511600-6355-11e9-9f87-b76ce93d3c3d.jpeg)

### Physical

![](https://user-images.githubusercontent.com/47136371/56452907-40fa6600-6356-11e9-81b2-2c4746a3c0a7.jpeg)
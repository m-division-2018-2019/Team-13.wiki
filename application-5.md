# # Gesture-Controlled Lock 
Control a lock by inputting a password via hand gestures.

# Introduction.

This project is easy to make and use. Feel free to use any kind of servo or latching mechanism with this project. This is meant to be a starting platform for a gesture based lock. Onto building;

I used a simple cardboard box and cut holes out of it to match where the components would go. You could solder this all to a piece of perfboard, but I just left it in the breadboard and connected jumper wires to the components. After I was finished, it looked like this.

|sl.no|components                        |mechanism                             |
|-----|----------------------------------|--------------------------------------|
|1    |aurdino uno                       |to store the data                     | 
|2    |LED - RGB Diffused Common Cathode |
|3    |adafruit standard LCD             |                                      |
|4    |Resistor 4.75k ohm                |                                      |
|5    |jumper wires                      |                                      |
|6    |resistor 1k ohm                   |                                      |
|7    |Sparkfun APDS 9960 
# Arrangement
Attach the LCD as shown. If you don't have a 10k potentiometer, use a 1k resistor going from contrast to GND. The APDS-9960 sensor will need to be shifted if using the Arduino Uno, so what I did is take the SCL and SDA and connect them to a 4.7k resistor, then draw them high by taking the 4.7k resistor to 3.3v. Then connect them to A4 and A5, accordingly (see schematic). The Arduino can run off of a 9v battery with a DC power barrel attached.


# Citation.

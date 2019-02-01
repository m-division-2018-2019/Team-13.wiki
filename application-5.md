# # Gesture-Controlled Lock 
Control a lock by inputting a password via hand gestures.

# Introduction.

This project is easy to make and use. Feel free to use any kind of servo or latching mechanism with this project. This is meant to be a starting platform for a gesture based lock. Onto building;

I used a simple cardboard box and cut holes out of it to match where the components would go. You could solder this all to a piece of perfboard, but I just left it in the breadboard and connected jumper wires to the components. After I was finished, it looked like this.

|sl.no|components                        |mechanism                                                |
|-----|----------------------------------|---------------------------------------------------------|
|1    |aurdino uno                       |to store the data                                        | 
|2    |LED - RGB Diffused Common Cathode |it generate combination colours                          |
|3    |adafruit standard LCD             |displays the text                                        |
|4    |Resistor 4.75k ohm                |controls the electrical circuit                          |
|5    |jumper wires                      |used to connect two points                               |
|6    |resistor 1k ohm                   |controls the electrical circuit                          |
|7    |Sparkfun APDS 9960                |offers ambient light and color measuring, gesture sensing|
# Arrangement
Attach the LCD as shown. If you don't have a 10k potentiometer, use a 1k resistor going from contrast to GND. The APDS-9960 sensor will need to be shifted if using the Arduino Uno, so what I did is take the SCL and SDA and connect them to a 4.7k resistor, then draw them high by taking the 4.7k resistor to 3.3v. Then connect them to A4 and A5, accordingly (see schematic). The Arduino can run off of a 9v battery with a DC power barrel attached.



# Citation.
1.https://create.arduino.cc/projecthub/products/buy/41?s=BAhJIhYzMTI4NyxCYXNlQXJ0aWNsZQY6BkVG%0A
2.3.https://www.newark.com/adafruit-industries/181/standard-lcd-16x2-extras-white/dp/53W5770?COM=ref_hackster
3.https://www.newark.com/adafruit-industries/181/standard-lcd-16x2-extras-white/dp/53W5770?COM=ref_hackster
4.4.https://www.newark.com/multicomp/mcmf0w4ff4751a50/metal-film-resistor-4-75kohm-250mw/dp/58K3862?COM=ref_hackster
5.https://create.arduino.cc/projecthub/products/buy/45?s=BAhJIhYzMTI4NyxCYXNlQXJ0aWNsZQY6BkVG%0A
6.https://www.petervis.com/electronics/Standard_Resistor_Values/1K0.html

7.https://create.arduino.cc/projecthub/gatoninja236/gesture-controlled-lock-e98332?ref=tag&ref_id=gesture&offset=6#toc-7--an-example-6

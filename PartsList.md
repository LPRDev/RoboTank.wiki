# Hardware

| Name (with Amazon link)                                                     | Approx cost | 
|-----------------------------------------------------------------------------|-------------|
| <a href="http://amzn.com/B002DR3H5S"> Tamiya Tank  kit</a>                  |    15.00    |          
| <a href="http://amzn.com/B001Q13BIU ">Tamiya double gear box </a>           |    10.00    |
| <a href="http://amzn.com/B00SZSFFY0 ">Arduino UNO R3 </a>                   |     9.00    |
| <a href="http://amzn.com/B00N426HCG">Proto Shield for Arduino R3 </a>       |    13.00    |
| <a href="http://amzn.com/B00SZSFFY0 ">Motor Shield (LD293)</a>              |     8.00    |
| <a href="http://amzn.com/B01N0G8BCV ">HC-SR04 Sonic Sensor with Bracket</a> |     3.00    |
| <a href="http://amzn.com/B00XDNBV8Q"> HC-06 bluetooth shield </a>           |     8.00    |
| <a href="http://amzn.com/B01CNZ9EEC"> 4 pin to Jumper cable </a>            |    10.00    |
| <a href="http://amzn.com/B008999TAG"> 40 pinright angle header </a>         |     5.00    |
| <a href="http://amzn.com/B00SUT4X6U "> 2500+ mah Power Bank </a>            |    10.00    |
| <a href="http://amzn.com/B00W8YFSPI"> Assorted breadboard wires </a>        |     6.00    |
| <a href="http://amzn.com/B01I0SORIE "> Nylon Standoffs and bolts </a>       |     9.00    |
| <a href="http://amzn.com/B00ZBU736I"> Single Pole Single throw switch</a>       |     2.00    |
|  Total  (your exact costs may vary)                                         |   108.00    | 

Note: This list includes parts not part of the original prototype built since some of the cabling parts used cannot be purchased in single quantities (e.g. the ribbon cable connectors). This list substitutes the Arduino Uno from the Arduino Mega to reduce the cost. These parts should work, but as with any open source project there are no guarantees. 

Note that for $10 mor one can order the <a href="http://amzn.com/B008MTZQYG">Arduino Mega, Protoype board, and LD293 </a> instead of the Arduino Uno and its protype board.
 
# Software (free)

* <a href="https://github.com/LPRDev/RoboTank"> RoboTank </a>
* <a href="https://play.google.com/store/apps/details?id=com.gundel.bluecontrol&hl=en"> Blue Control android app </a>(free) </a>
* <a href="https://www.arduino.cc/en/main/software">Arduino IDE</a>

# Notes about the Arduino Prototype pictures
The RoboTank prototype was built with an Arduino Mega (the Mega has 4 serial ports). It turns out that the SR04 can interface with the Arduinos Analog pins (e.g A0and A1), so the mega was not necessary. Instead any Arduino with a serial port and analog pins (such as the Arduino Uno) should work fine. 

The RoboTank prototype was created using a 16 pin ribbon cable with an 8 pin socket connector in the opposite side (8 pins went unused). While this a good sturdy approach it forces one to buy a dozen or so connectors since they are not sold individually. An alternative approach is to purchase a cable with a 4 pin header that connects to the HC-05 sensor and to the HC-06 Blue tooth shield. You can find such a cable here: 
* <a href="https://www.amazon.com/Cables-Grove-Female-Jumper-Grove-Conversion/dp/B01CNZ9EEC/ref=sr_1_7?s=electronics&ie=UTF8&qid=1483658938&sr=1-7&keywords=4+pin+ARDUINO+CONNECTOR"> Cables-Grove - 4 Pin Female Jumper To Grove 4 Pin Conversion Cable (5 Pcs Per Pack)</a>

Also the Robotank prototype was originally created using a 6v NiCad battery pack. It has been updated to use a USB battery bank, but the pictures have not been updated.


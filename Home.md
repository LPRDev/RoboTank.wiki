<a href="https://github.com/LPRDev/RoboTank/blob/master/images/RobotTank1.jpg">
<img src="https://github.com/LPRDev/RoboTank/blob/master/images/RoboTank1_Small.png" align="right" width="25%" height="25%">
</a>
#RoboTank

This wiki will outline the steps to recreate the RoboTank

# Build the Tamiya Double gear box
<a href="http://www.tamiya.com/english/products/70168double_gearbox/top.jpg">
<img src="http://www.tamiya.com/english/products/70168double_gearbox/top.jpg" align="left" width="25%" height="25%">
</a>
The <a href=Tracked Vehicle Chassis Kit> Tamiya Tracked Vehicle Chassis Kit</a> (aka the "Tank" kit) comes with a single motor gear box. To allow the tank to turn its necessary to to the <a href="http://www.tamiya.com/english/products/70168double_gearbox/index.htm"> Tamiya double gear box kit. 

The Tamyia Double Gearbox should be assembled using the 114.7:1 gear ratio (see the instructions that come with the kit). Using a lower gear ration proved to be too much for the small motors to handle. The Gearbox can be reconfigured to one of four gear ratio settings. To get higher speeds on can reconfigure the box for a lower gear ratio, however the tank may be difficult to start and may shorten the battery life.

# Building the Tank Platform using the Tamiya Tracked Vehicle Chassis Kit
<a href="http://www.tamiya.com/english/products/70108tracked_vehicle/top.jpg">
<img src="http://www.tamiya.com/english/products/70108tracked_vehicle/top.jpg" align="right" width="25%" height="25%">
</a>
Assemble the Tamiya Tank in accordnace witht eh instructions, however, do NOT mount the motor since you will be using the double gearbox instead.

Once the tank is assembled, cut a small hole of the tank platform , about 1/2 inch from the front of the tank, large enough to fit the SPST power switch. secure the switch with screws.

The Tamiya tank kit a rather cramped when it comes to placing an Arduino on board. adding a second tier is a good idea and can be done by using 1" standoffs at each of the four corners. Cut a board approximately the same size as the main platform and create a small 1" square hole on the new tier about 1 inch from the front to allow cables to get the the main tier. Secure the gearbox and the treads before mounting the new tier. 

# Wiring up the Robotank
<a href="https://github.com/LPRDev/RoboTank/blob/master/images/TankWireDiagram.png">
<img src="https://github.com/LPRDev/RoboTank/blob/master/images/TankWireDiagram.png" align="right" width="25%" height="25%">
Consider using cables to create a clean looking and durable Robot (See next section). This section will describe the wiring which can be done with any type of wire. 

## Power
Solder a wire from the positive battery lead to one side of the switch. Solder a second wire to the other side of the switch. Strip 1/4 inch off the second for powering the Arduino and motor shield.  

## Cables
<a href="https://https://github.com/LPRDev/RoboTank/blob/master/images/100_9313.jpg">
<img src="https://github.com/LPRDev/RoboTank/blob/master/images/100_9313.jpg" align="right" width="25%" height="25%">


Use of cables is highly recommended. The type of cabling available can change fro tie to time. for the prototype a 16 pin ribbon cable was used with a 16 pin right angle quick disconnect and an 8 pin cable end. 
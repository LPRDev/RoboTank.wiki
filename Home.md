<a href="https://github.com/LPRDev/RoboTank/blob/master/images/RobotTank1.jpg">
<img src="https://github.com/LPRDev/RoboTank/blob/master/images/RoboTank1_Small.png" align="right" width="25%" height="25%">
</a>
#RoboTank

This wiki will outline the steps to recreate the RoboTank

# Get the parts
  The <a href="https://github.com/LPRDev/RoboTank/wiki/PartsList"> RoboTank parts list page</a> has detials on what can be used to recreate the RoboTank. Substitutions to these can be made as needed.
  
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
Assemble the Tamiya Tank in accordance with the instructions, however, do NOT mount the motor since you will be using the double gearbox instead.

Once the tank is assembled, cut a small hole of the tank platform , about 1/2 inch from the front of the tank, large enough to fit the SPST power switch. secure the switch with screws.

The Tamiya tank kit a rather cramped when it comes to placing an Arduino on board. adding a second tier is a good idea and can be done by using 1" standoffs at each of the four corners. Cut a board approximately the same size as the main platform and create a small 1" square hole on the new tier about 1 inch from the front to allow cables to get the the main tier. Secure the gearbox and the treads before mounting the new tier. 

Once the second tier has been attached, the Sonic Sensor mount can be attached. Use the screws that (hopefully) come with the mount to secure it to the board. The mount should also come with screws to attach the sensor itself. 

# Wiring up the Robotank
<a href="https://github.com/LPRDev/RoboTank/blob/master/images/TankWireDiagram.png">
<img src="https://github.com/LPRDev/RoboTank/blob/master/images/TankWireDiagram.png" align="right" width="25%" height="25%"></a>
 
## Power
Solder a wire from the positive battery lead to one side of the switch. Solder a second wire to the other side of the switch. Strip 1/4 inch off the second for powering the Arduino and motor shield.  

### USB Power Cable

If you are using the power bank all you need is a USB cable. This will need to be cut to expose the wires. Once cut to the desired length (probably around 3 inches) strip off the last 1/2 inch of the outer cable layer . You should be able to find a the red power and black ground and strip 1/4 inch from both of those. These wires will go directly into the EXT_PWR connector on the LD293 (Red goes into + and Black goes int GND). Use the screws to secure the wires in place.  

## Sonic Sensor

## Bluetooth shield

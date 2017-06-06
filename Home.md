<a href="https://github.com/LPRDev/RoboTank/blob/master/images/RoboTank1.png">
<img src="https://github.com/LPRDev/RoboTank/blob/master/images/RoboTank1_Small.png" align="right" width="25%" height="25%">
</a>
# RoboTank

This wiki will outline the steps to recreate the RoboTank

# Get the parts
  The <a href="https://github.com/LPRDev/RoboTank/wiki/PartsList"> RoboTank parts list page</a> has details on what can be used to recreate the RoboTank. Substitutions to these can be made as needed.
  
# Build the Tamiya Double gear box
<a href="http://www.tamiya.com/english/products/70168double_gearbox/top.jpg">
<img src="http://www.tamiya.com/english/products/70168double_gearbox/top.jpg" align="left" width="25%" height="25%">
</a>
The <a href=Tracked Vehicle Chassis Kit> Tamiya Tracked Vehicle Chassis Kit</a> (aka the "Tank" kit) comes with a single motor gear box. To allow the tank to turn its necessary to to the <a href="http://www.tamiya.com/english/products/70168double_gearbox/index.htm"> Tamiya double gear box kit</a>. 

The Tamyia Double Gearbox should be assembled using the 114.7:1 gear ratio (see the instructions that come with the kit). Using a lower gear ration proved to be too much for the small motors to handle. The Gearbox can be reconfigured to one of four gear ratio settings. To get higher speeds on can reconfigure the box for a lower gear ratio, however the tank may be difficult to start and may shorten the battery life.

# Building the Tank Platform using the Tamiya Tracked Vehicle Chassis Kit
<a href="http://www.tamiya.com/english/products/70108tracked_vehicle/top.jpg">
<img src="http://www.tamiya.com/english/products/70108tracked_vehicle/top.jpg" align="right" width="25%" height="25%">
</a>
Assemble the Tamiya Tank in accordance with the instructions, however, do NOT mount the motor since you will be using the double gearbox instead.

Once the tank is assembled, cut a small hole of the tank platform , about 1/2 inch from the front of the tank, large enough to fit the SPST power switch. secure the switch with screws.

The Tamiya tank kit a rather cramped when it comes to placing an Arduino on board. adding a second tier is a good idea and can be done by using 1" standoffs at each of the four corners. Cut a board approximately the same size as the main platform and create a small 1" square hole on the new tier about 1 inch from the front to allow cables to get the the main tier. Secure the gearbox and the treads before mounting the new tier. 

Once the second tier has been attached, the Sonic Sensor mount can be attached. Use the screws that (hopefully) come with the mount to secure it to the board. The mount should also come with screws to attach the sensor itself. 

Lastly drill holes for the standoffs to mount the Arduino. 1/2" standoffs should be sufficient to hold the Arduino. lay the Arduino on top of the top tier (USB port should point to the rear of the tank) and carefully place a pencil in each of the Arduino mounting host to make marks for the drill. Once the holes are made, screw in all four standoffs , and the Arduino. 

# Prepare the prototype board
<a href="https://github.com/LPRDev/RoboTank/blob/master/images/Robotank_Proto_Wiring.png">
<img src="https://github.com/LPRDev/RoboTank/blob/master/images/Robotank_Proto_Wiring.png" align="right" width="35%" height="35%"></a>
Unfortunately the prototype board does have pass though headers to attach the cables to, so a prototype board is necessary. Break off 2 sets 4 pins from the 40 pin right angle Male pin header. Solder one set of Male pin headers to the last row of holes facing the front of the prototype board on the right side (assuming the prototype board is mounted on top of the Arduino placed in the last step) and on on the left side (note diagram to the right).

Find the Tx, Rx, Ao, A1 , Vcc, and Gnd pins. Note the connections on the wiring diagram to the right for both the Sensor and Bluetooth shield and solder wires for all connect. When done connect the wires for the Sonic Sensor and bluetooth devices. Use a multimeter to verify the connections. 

# Wiring up the Robotank Motor Shield
<a href="https://github.com/LPRDev/RoboTank/blob/master/images/Robotank_Motor_Wiring.png">
<img src="https://github.com/LPRDev/RoboTank/blob/master/images/Robotank_Motor_Wiring.png" align="right" width="50%" height="50%"></a>

Cut 4 wires (2 for each motor, preferably different colors) to connect the Motor shield to the motor. Strip 1/4 inch from each end. Solder one wires to each of the motors power tabs (two per each motor). Insert the other end into the Motor shields input bracket and tighten with a small screw driver (M1-M2 connections in the diagram to the right). If the tank ends up moving one of the treads in the wrong direction simply swap 2 of the connection on the motor shield (e.g. swap pins going to M1).
   
## Power
Solder a wire from the positive battery lead to one side of the switch. Solder a second wire to the other side of the switch. Strip 1/4 inch off the second for powering the Arduino and motor shield.  

### USB Power Cable

If you are using the power bank all you need is a USB cable. This will need to be cut to expose the wires. Once cut to the desired length (probably around 3 inches) strip off the last 1/2 inch of the outer cable layer . You should be able to find a the red power and black ground and strip 1/4 inch from both of those. These wires will go directly into the EXT_PWR connector on the LD293 (Red goes into + and Black goes int GND). Use the screws to secure the wires in place.  

## Attach the Shields

<a href="https://g<a href="https://github.com/LPRDev/RoboTank/blob/master/images/100_9311.jpg">
<img src="https://github.com/LPRDev/RoboTank/blob/master/images/100_9311.jpg" align="right" width="25%" height="25%"></a>
At this point the wiring should be completed and the shields can be mounted. Place the Motor shield on top of the Arduino (line up the back pins as not all the pins pass through). Next attach the 4 pin cable to the Sonic Sensor and the blue tooth sensor. Once again use a mutli meter to check the connection from the Arduino pins to the shield pins.

At this point the RoboTank should be completely assembled.

# Installing the Software

Once this repo has been cloned, an Arduino project can be created using the Arduino IDE. The file to ipn in Robotank.ino since the IDE will rebuild the sketch based upon that file. Verify the sketch to make sure the files have downloaded properly. The software can be loaded into the Arduino from the IDE using a simple USB cable. Once the software is loaded, power off the Arduino and it should be ready for its first run.. 

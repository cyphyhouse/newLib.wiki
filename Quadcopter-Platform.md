# PARTS LIST
The specific parts list, which includes links, can be found [here](https://docs.google.com/spreadsheets/d/1qOZXdR77L21fgOifugkJblPrc6lNz1KC1MrKqW0yedM/edit?usp=sharing)
## Basic Rundown:
1. frame + arms
2. navio2 + raspberry pi 3
3. four motors + props
4. BEC
5. power module
6. 4 in 1 ESC
7. telemetry receiver
8. battery
9. a bunch of wire
10. 12 female 3.5mm bullet connectors
11. some XT60 connectors
12. (needed if using vicon) motion capture markers

# PROCEDURE
This is a basic list of steps to run through when creating a quadcopter. It is recommended to consult another guide for more in-depth information, such as the one for [Arducopter](ardupilot.org/copter/docs/initial-setup.html). Remember to shield any exposed metal on the wires with shrink-wrap in order to prevent short-circuits.
1. Create two three-way splices (red and black) by soldering two wires together and then soldering that to a third wire.
2. Solder male XT60 connectors to the splice ends to form three red and black pairs. The red wire goes to the positive terminals on the XT60 connectors, and the black wire to the negative terminals.
3. Solder a female XT60 connector to the BEC to connect it to one of the ends of the splice. Then connect the power module to a second end.
4. Solder the 12 bullet connectors to pieces of wire and then solder those wires to the ESC.
5. Solder a female XT60 connector to the ESC to connect it to the last end of the splice.
6. Connect the bullet connectors to motors after mounting the motors to the quadcopter arms. 
7. Drill holes into the quadcopter frame (if necessary) to mount the Raspberry Pi 3.
8. Use normal screws to mount the RPi with the NAVIO2 controller. Make sure the arrow on the NAVIO2 points towards the nose and that it is more or less facing directly north relative to the frame.
9. Short channels 3 and 4 on the RC receiver before plugging it in.
10. Mount RC receiver to quadcopter frame, connect to PPM channel on NAVIO2.
11. Connect signal wires from ESC to the NAVIO2 pins. The wires should be colors like orange, blue, green, and yellow.
12. Place battery such that the frame balances roughly around the center of gravity, which should be close to the center of thrust (see [frame manual](http://www.team-blacksheep.com/tbs-discovery-manual.pdf) page 24 for more details).

# DRONE PARAMETERS
* Set these through a GCS (ground control station). A good Linux one is [QGroundControl](http://qgroundcontrol.com/) and a good Windows one is [Mission Planner](http://ardupilot.org/planner/docs/common-install-mission-planner.html).
* Make sure to calibrate the compass and accelerometer first (GCS should warn you anyway).
* Make sure to adjust the polarities on the motors so that they spin the proper way. Changing the spin direction is as easy as switching two of the three wires connected to the motors.

## Advanced parameters to set:
* EK2_GPS_CHECK = 29 - not sure if this matters
* ARMING_CHECK = 6
* SYSID_MYGCS = 1 - needed to set mavros as GCS
* GPS_TYPE = 14 - enable HIL_GPS
* GPS_TYPE2 = 14 - MAV GPS
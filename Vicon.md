# Installing VRPN client

Before using the Vicon to track a robot, you'll need to install the vrpn_client_ros package on every machine that needs to access the robot's position. This can be done by running the command `sudo apt-get install ros-<distribution>-vrpn-client-ros`; where the `<distribution` is the ROS distribution running on your computer.

For example, for indigo, you would:

`sudo apt-get install ros-indigo-vrpn-client-ros`

for kinetic:

`sudo apt-get install ros-kinetic-vrpn-client-ros`


# Setting up the Vicon System
* Login into the Host Computer directly connected to the Vicon box
* Turn on the Vicon box by pressing the power button
* On the Host Computer, open the Tracker 3.6 application
* To track a robot, click on the "Objects" tab, hold the Shift key while clicking on all the robot markers on the 3D-view, select a name, and then click on the "Create" button. 
NOTE: the name you give this object will be relevant later, when setting up a vrpn_client connection.
* For more information on the software, please refer to the [official manual](https://docs.vicon.com/display/Tracker36/Vicon+Tracker+User+Guide).
* You'll also need to get the IP address of the computer connected to the Vicon box (it is normally 192.168.1.2, but it might change). This could be done by opening a command prompt on the computer connected to the Vicon box and typing in `ipconfig` and examining the ip addresses of the connected machines.

# Accessing the Vicon data from another computer
* Verify that the Tracker 3.6 application is still running on the Host Computer
* Launch the vrpn_client_node using the command
`roslaunch vrpn_client_ros sample.launch server:=<Host Computer IP>`
* The node will now publish a topic called `<tracker name>/pose`, where `<tracker name>` is the name chosen when creating the object.
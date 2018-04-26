 work in progress 

# Setting up the Vicon System
* Login into the Host Computer directly connected to the Vicon box
* Turn on the Vicon box by pressing the power button
* On the Host Computer, open the Tracker 3.6 application
* To track a robot, click on the "Objects" tab, hold the Shift key while clicking on all the robot markers on the 3D-view, select a name, and then click on the "Create" button
* For more information on the software, please refer to the [official manual](https://docs.vicon.com/display/Tracker36/Vicon+Tracker+User+Guide).

# Accessing the Vicon data from another computer
* Verify that the Tracker 3.6 application is still running on the Host Computer
* Launch the vrpn_client_node using the command
`roslaunch vrpn_client_ros sample.launch server:=<Host Computer IP>`
* The node will now publish a topic called `<tracker name>/pose`, where `<tracker name>` is the name chosen when creating the object.
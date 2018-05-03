_Detailed overview, setup instructions, and documentation of the steps we did can be found [here](https://sites.google.com/view/nicolechan/home?authuser=0)*._

## Getting started on developing and testing for the car:
_Assuming you are working with an assembled car (more or less following the steps outlined [here](http://f1tenth.org/car-assembly) predominantly, with the help of [these steps](https://sites.google.com/view/nicolechan/cyphyhouse-work/build-process?authuser=0)), you might be wondering how you should..._
* **Set up your local machine:**
    * Install ROS (Kinetic or Indigo) on Ubuntu (use VM if needed, Nicole uses Ubuntu 14.04 with Parallels on OS X)
    * Your favorite IDE (or not) for Python or C++
* **Implement a new "task" application:**
    * What components will you need (e.g. LIDAR, IMU, motors)? Understand existing message types for interfacing with these. Consider writing a launch file to initiate all the necessary scripts/processes for running each of these components.
    * Is there an existing ROS package for achieving what you want to do (e.g. SLAM)?
    * Write a program as usual in your choice of Python or C/C++. Can use standard libraries and import additional libraries, the main difference within the ROS framework is adding in ROS libraries (which provides objects like ROS nodes and methods for communication between ROS processes).
* **Build a "driver"** (an application that interfaces with the hardware component and likely processes its output data if it is a sensor):
    * What libraries do you need (e.g. OpenCV)?
    * If there is custom firmware involved (e.g. the Arduino code for Teensyduino), make sure that you're bridging the two sides (e.g. setting consistent baud rates or using the same libraries to enable passing ROS message types or creating ROS nodes). 
    * This is much like writing any task application, but your mindset is to keep this application as reusable as possible for a single component (e.g. stereo camera) or class of component. 
* **Add/swap out a part:**
    * Physical mount: we now have a couple sensor mount design options to take inspiration from (and many loose parts that can be reused/repurposed). If it's more than a minor change, consider re-designing the sensor mount altogether. 
    * Configure the component: follow the manufacturer's instructions for configuration. If the new part has its own microprocessor (e.g. the IMU or Teensyduino), you will likely need additional software like Arduino IDE to write/edit/load the firmware. (Other components like the LIDAR or Picostation still required some initial configuration to set up IP addresses or choose mode of operation.)
    * Configure your machine: using the serial port? Figure out the name of the port assigned to your component; consider creating an alias. 
    * Driver: if your goal is to get it running as quickly as possible, then first search for ROS packages that support interfacing with this component (e.g. we use the razor_imu_9dof package for our IMU and rosserial_python to exchange ROS messages with the Teensyduino). 
* **Debug!**
    * Hardware rarely runs as smoothly as you want (consistently). Run older stable code (e.g. the remote keyboard control app) to isolate the problem (e.g. communication error on the ROS layer, malfunctioning auxiliary part like Teensyduino, or bad physical connector.) If anything goes wrong, you should get familiar with the build procedure to understand how each component and interconnection works. 
    * Software: if you're writing a new app, you can test/debug by 1) watching the messages passed on ROS topics, 2) running it in a simulator like Gazebo (doable but somebody needs to set this up), 3) keeping the car on a stand so that it can't wreck itself (or keeping the motors off altogether). 





*Some of this has been ported to the [wiki in our corresponding repo](https://github.com/cyphyhouse/f1tenth_code/wiki), with the addition of some work that Tanya completed.
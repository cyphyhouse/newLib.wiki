### Prerequisites: 
1. On quadcopter:
2. On local machine: 

### Hardware setup:
* Vicon [instructions here](https://github.com/cyphyhouse/newLib/wiki/Vicon)
* Quadcopter:
    1. Plug in battery pack (see here for placement)
    2. Power on
    3. SSH from local machine (add link to instructions)

### Software instructions:
* Local machine:
    * _Set up StarL application code_
        1. Pull code from newLib (quadcopter branch)
        2. Edit `newLib/src/main/java/testmain/TestMain.java` as follows:
            1. Set number of robots participating to [2?]
            2. Create a new `BotInfoSelector` object
            3. Set `apptoRun` to []
            4. Change `selectedRobot` to [1]
        3. Edit `newLib/src/main/java/testmain/BotInfoSelector.java` as follows:
            1. [Set IP]
        4. Run `mvn clean install`
        5. Push changes to repo
        6. Repeat step 2 but ensure that `selectedRobot` is now 0.
        7. Run `mvn clean install`
    * _Run StarL code and UI application_
        1. Launch RosBridge server: `roslaunch rosbridge server rosbridge websocket.launch`
        2. Launch VRPN client to receive VICON data: `roslaunch vrpn_client_ros sample.launch server:=192.168.1.2`
        3. Clear the following files (in [insert directory]): `tasks.txt` and `erase.txt`
        4. In newLib/UI_files, run `vrpn_wrapper.py` and `gui_simply.py`
        5. In newlib, start StarL app with `./run.sh`
* Quadcopter (via SSH):
    1. 
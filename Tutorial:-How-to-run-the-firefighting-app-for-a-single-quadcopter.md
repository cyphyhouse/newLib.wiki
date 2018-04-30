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
_(Set up StarL application code)_
    1. Pull code from newLib (quadcopter branch)
    2. Edit `newLib/src/main/java/testmain/TestMain.java` as follows:
    3. Edit `newLib/src/main/java/testmain/BotInfoSelector.java` as follows:
    4. Run `mvn clean install`
    5. Push changes to repo
    6. Repeat step 2 but with the following edits:
    7. Run `mvn clean install`
_(Run StarL code and UI application)_
    8. Launch RosBridge server: `roslaunch rosbridge server rosbridge websocket.launch`
    9. Launch VRPN client to receive VICON data: `roslaunch vrpn_client_ros sample.launch server:=192.168.1.2`
    10. Clear the following files (in [insert directory]): `tasks.txt` and `erase.txt`
    11. In newLib/UI_files, run `vrpn_wrapper.py` and `gui_simply.py`
    12. In newlib, start StarL app with `./run.sh`
* Quadcopter (via SSH):
    1. 
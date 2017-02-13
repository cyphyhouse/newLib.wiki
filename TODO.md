change incomms and outcomms to input port and output port

Directory structure 


comms : 
* 1. messagecontents (possible rewrite)  
* 2. messageresults 
* 3. robotmessage
* 4. smartcommshandler 
* 5. smartupcomthread
* 6. udpgpsreceiver (rewrite) 
* 7. udpmessage  

exceptions (leave as is) 
functions (leave as is)

gvh :
* 1. comms 
* 2. basejavaclass(for all incoming messages, start as new threads, write ) 
* 3. globalvarholder (add incoming comm classes, outgoing comm classes, how often to update gpsinfo ) 
* 4. gps (same) 
* 5. id (same) 
* 6. logging. javalogging(Done) 
* 7. Realgvh (update corresponding to super) 
* 8. simgvh (update corresponding to super and the gps) 
* 9. simlogging (same) 
* 10. trace (same) 

harness: same 
interfaces : same 
models: same / based on what hardware people give us

motion: 
* 1. bluetoothCommands : put in handler template 
* 2. motionautomation for all three: add handler 
* 3. motionparameters: same (hardware people update) 
* 4. pidcontroller: same 
* 5. reachavoid : same 
* 6. robotmotion: add handler 
* 7. rrtnode: same 

objects : 
get rid of handlermessage 

UPDATE SIMULATION after . 

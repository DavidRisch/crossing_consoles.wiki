## Meeting Minutes 02.03 & 09.03

### Time
~12:00 - 12:30
### Participants
Julian, Martina, David, Anne
### Subject
Discuss Communication Reset and Acknowledges
### Results
* Connection Timeout:
  * Server Side: Delete client connection
  * Client Side: Connection to Server lost, throw exception & close application
* Documentation needs to be migrated from GitHub Wiki to Doxygen, all documentation should be at one place
* Connection Reset closes connection deliberately, create and send *ConnectionResetMessage*
* Communication should remain independent from GameServer (can be run in separate thread)

### Next Meeting
16.03 



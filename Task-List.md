***
This is a very primitive project management system, which we will use to track progress...
Please make your name bold next to the task you are currently working on, and italicized next to tasks that you have worked on previously.

### Vision ###
Team: Peter, Patricia
To Do:
* Detect boundaries
* Detect robots
* Detect ball - **Kuba Kaszyk**

Completed: 
* Obtain video feed - 22.01 - **Kuba Kaszyk**, **Peter Macgregor**, **done**: _Using OpenCV 2.4.7 with Python also loaded with v4l4j (Java), will explore the benefits of each_

### Mechanics ### 

Team: Nur, Peak
To Do:
- Prepare attacker for the 2nd milestone (kicker) - 25.01 - **Nursultan Askarbekuly**, **in process:**
_would be good to have something like [this one](http://www.youtube.com/user/SDPGroup82011)_
- Prepare defender for the 2nd milestone (kicker) - 25.01:
_something fairly simple can be done for it_
- Research different parts that would fit into our budget - 24.01 - **Nursultan Askarbekuly**, **in process**:
_talked to Garry about a possibility of having holonomic wheels. Its approximate coast (for 4 wheels and required parts coming with them) is around £50. Also every wheel has to be independently driven, which make it a requirement to have a motor for each. Then the robot is to have at least 5 motors (another one is for the kicker), which causes some technical difficulties to it (we have only 3 sockets in nxt). overall it might be an option in future._

Completed:
- Prepare attacker for the 1st milestone  - **Nursultan Askarbekuly**, **done**:
_the main body with the light sensor, using bigger wheels to see what effect does it have_
- Prepare defender for the 1st milestone - **Nursultan Askarbekuly**, **done**:
_the main body with the light sensor, mostly following the instruction in the lego kit_

### Robot Programming & Communications ###
Team: Andy, Egidijus
To Do: 
* Establish connection between robots and computer - 24.01 - **Andrew Leith**
* Send coordinates of ball to robot
* Follow boundaries (currently using light sensor) - 24.01
* Kick ball

Completed: 

### AI/Computation ###
Team: Aris, Roy, Kuba
To Do:
* Image processing of video feed
* Advanced decision making for Defender
* Advanced decision making for Attacker

Completed: 
* Set up Eclipse project, decide package structure, modularization - 24.01 - **Kuba Kaszyk**

###Milestone 1###

**See wiki page for more details on progress [here](https://github.com/kubakaszyk/sdp/wiki/Milestone-1)**

* Tracing boundaries - Completed **Roy , Peter**
* Halting at starting - Completed **Aris, Andrew**
* TODO: Smoother movement.
* TODO: Constract the robot more compactly to improve accuracy at halting 

###Milestone 2###

* Construct kicker
* Program robot to kick ball

###Other Tasks###
* Recognize robot
* Recognize ball - Completed **Kuba**
* Create abstract representation of world
* Communicate between computer and robot
* Compute coordinates of ball in relation to abstract world
* Compute coordinates of robot in relation to abstract world
* Program robot to move towards ball
* Program robot to kick ball (algorithms deciding best kick)
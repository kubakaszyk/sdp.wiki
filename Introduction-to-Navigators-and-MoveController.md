  Since the API of lejos is continuously evolving, there have been several errors or out-of-date classes in the API. Hence the code for navigation from previous groups may not be able to be applied to the current project, and there may be errors as well. So just be patient while you run your code, that may be not your fault.


The navigator (http://www.lejos.org/nxt/nxj/api/lejos/robotics/navigation/Navigator.html) is a class that allow us to set up way points for the robot and drives the robot along the route smoothly. The waypoint is a relative position to the initial spot (and initial direction). It must be used together with the MoveController.

For the MoveController (http://www.lejos.org/nxt/nxj/api/index.html?overview-summary.html), i.e. the pilot, there are several build-in pilots in lejos (DifferentialPilot, OminiPilot, SteeringPilot and etc.) for different types of design. In this project, I think the pilot we will need to use is the DifferentialPilot (http://www.lejos.org/nxt/nxj/api/lejos/robotics/navigation/DifferentialPilot.html). 

After setting this staff up, the only thing we need to set up is just to set the postion and let robot do the left.

By Roy
29/01/2014
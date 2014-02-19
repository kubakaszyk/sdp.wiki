MAIN:

Keep this part simple. Only initiation, and call main functions of the other part can be here.

VISION:

The vision returns precise information about the location, orientation of the robots, the position and moving status of the ball using the coordinate system.

Besides, the vision needs to recognise the white area and find a way to represent this area.

As I see, the vision system has already been quick enough. Only the precision is lacked here.

ROBOT and CODE:

The robot should be more quick and precise.

The robot should NOT do turning or any other behaviour based on its own knowledge.

The robot may need some extra sensor for grabbing the ball.

The abortion function should be implemented.

The robot should be able to do turning and moving together.

COMMUNICATION:

The communicator should be able to send more kinds of command.

And the communicator should do the job of translating information if needed.


AI:

Strategy will be an object to keep track of the world.

The state and the strategy should be combined.

The state will be used for communication and better coding.

(e.g.  When defender gets the ball, it tells the attacker to switch to the state where it prepares for the ball’s coming)

Listener will be used for quick reaction.

To avoid sending too many commands, we use GOAL to help this.

(e.g. Every time we calculate a  goal for one robot, a function will be used to judge whether the two gal are similar or the same, and then decide whether we should change to the new goal)

A goal cannot be replaced unless it’s necessary.

After the decision of a goal, we then calculate how to do that.

There will be different methods to achieve a same goal.

OTHER:

The geometry package will only be used for location and calculation, will not be used in command.

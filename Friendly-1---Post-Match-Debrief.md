Friendly 1 - Post Match Meeting

In attendance:
Alex Bordallo
Andrew Leith
Peter Macgregor
Kuba Kaszyk
Zhang Chen
Peak Limpiti
Egidijus Skinkys
Nur Askarbekuly

-------------------------------------
1) HARDWARE
We agreed that the team would like a faster turnaround on hardware improvements. The 2nd robot is potenitally of a more stable design and requires further testing to check if it meets our requirements. The kicker on the 2nd robot also requires testing to check if this has improved performance over the current design. It was agreed that once these aspects of the 2nd robot were testing, feedback would be provided to Nur who would then build two identical robots meeting the improved specification. There should always be a built robot available for testing. 

-DEADLINES & PERSON RESPONSIBLE
  - Testing of 2nd robot kicker - 4PM - THURSDAY 27TH FEB - ANDY
  - Testing of 2nd robot stability - 4PM - THURSDAY 27TH - EGIDIJUS
  - Written feedback to Nur on improvements - 8PM - THURSDAY 27TH - ANDY + EGIDIJUS
  - Two identical robots ready for testing - 9AM - SATURDAY 1ST MARCH - NUR
  - Any movement or kicker code refinements completed - BY END OF SATURDAY 1ST MARCH - ANDY/EGIDIJUS

2) AI/STRATEGY 
It was expected that the majority of time going forward would be spend on de-bugging/testing and refining the AI code and the team structure may need to change to support this in the future. Potential issues were noted concerning the calculated angle that the robot will move within the PC code. We require a single consistant approach to angle calculation with a final 'conversion to 255'  being done immediately before sending over bluetooth. Review code in the Commands class to ensure that getAngle and getOrientation give the correct angle to AI. A testing schedule with deadlines was agreed to ensure a working robot for the assessed friendly next week. It was agreed that Andy would move into a testing role while still maintaining communications and any issues relating to the I2C board/kicker.

-DEADLINES & PERSON RESPONSIBLE
  - Testing of movement co-ordinate system - (Robot should be able to move to a point generated in the PC code). - BY END OF WEDNESDAY 26TH FEB - KUBA/PEAK/ROY/ANDY/ARIS
  - Robot should be able to intercept the ball - BY END OF FRIDAY 27TH FEB - KUBA/PEAK/ROY/ANDY/ARIS
  - Robot should be able to catch ball - BY END OF SATURDAY 1ST MARCH - KUBA/PEAK/ROY/ANDY/ARIS
  - Robot should be able to go to a kicking position and kick - BY END OF SUNDAY 2ND MARCH - KUBA/PEAK/ROY/ANDY/ARIS

The time between Monday and the assessed friendly on Wednesday should be used for any final testing required but core functionality should be finished before the end of the weekend. The team agreed that we should be aiming for at least 3/4 in the assessed friendly.

3) VISION
The team agreed that although vision was performing as expected, someone should be retained to improve and maintain the code base. Peter (with the help of Patrica when available) agreed that he would carry out the following tasks:

  - Continue with robot tracking improvements started on the Wednesday morning. 
  - Try to cope with the changable light on the 2nd pitch
  - Implement the ability to save the GUI settings to file to enable quick loading
  - Update the wiki page about starting and setting up the GUI (order of adjustments etc)
  - Print AI information to the Vision GUI to aid debugging. 

It was agreed that the printing of de-bugging information to the GUI would be of significant benefit and that this should be prioritised. The rest of the items were nice features that would be good to implement over the course of the following weeks as time allowed. 

4) OTHER 

Andy will implement a fix to the Bluetooth connection to catch the exception when the PC closes the connection. This will then re-start the bluetooth connection. 

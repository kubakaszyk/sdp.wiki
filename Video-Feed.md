These are instructions on how to set up the video feed in Java using v4l4j. Note that this will only work on computers that **are connected to a web cam**, and has only been tested on the DICE machines in the 3rd floor open area. 


1. Pull the most recent version of the **vision-test** branch.
2. Into eclipse, import the **vision** project found in the _vision3_ directory.
3. Right click on the imported project, select _Build Path -> Configure Build Path_.
4. Under the **Libraries** tab, select **v4l4j.jar**.
5. Click on the arrow next to it to show the drop-down options.
6. Edit the **Native Library Location** to include the path to the two **.so** files.
7. Close the Build Configurations. 
8. Select the class which you will be running the video feed from (as of now this is SimpleViewer.java).
9. From the main task bar at the top, select _Run-> Run Configurations_. 
10. Click **New** under the **Environment** tab.  
11. Under **Name** enter *LD_LIBRARY_PATH*.
12. Under **Value** enter the relative path from the main directory of your project to the directory containing the **.so files**.

## One-off set-up

Before running vision, create a directory named 'constants' in the root directory of the eclipse project. i.e. there should be a directory '.../MindstormTroopers/constants/'.

## Setting up the thresholds for the first time.

1. First of all, make sure the boundaries have been detected correctly. Go to the 'General Settings' tab and select 'Show Boundaries' to see. If they haven't been detected correctly, click 'recalculate boundaries' to try again. Sometimes, robots or people near the boundaries can stop them being detected correctly.

2. Next, we detect the plates on top of the robots. Go to the 'green plates' tab. This is the trickiest bit of vision. With no change to the thresholds, they will start like this:

![](http://i.imgur.com/9ZjZikn.png)

## One-off set-up

Before running vision, create a directory named 'constants' in the root directory of the eclipse project. i.e. there should be a directory '.../MindstormTroopers/constants/'.

## Setting up the thresholds for the first time.

1. First of all, make sure the boundaries have been detected correctly. Go to the 'General Settings' tab and select 'Show Boundaries' to see. If they haven't been detected correctly, click 'recalculate boundaries' to try again. Sometimes, robots or people near the boundaries can stop them being detected correctly.

2. Next, we detect the plates on top of the robots. Go to the 'green plates' tab. This is the trickiest bit of vision. With no change to the thresholds, they will start like this:

![](http://i.imgur.com/9ZjZikn.png)

Vision only searches for plate pixels within a certain distance of the plate pixels on the previous frame, which can make initial calibration a little bit difficult. Play with the thresholds to find the plates. Try increasing the minimum 'value' slider to just above 64 which gives me:

![](http://i.imgur.com/ncEo4nQ.png)

Then, increase the minimum 'saturation' slider to stop it detecting the white edges:

![](http://i.imgur.com/7v03TEB.png)

Now just a bit more to get rid of that last bit on the left:

![](http://i.imgur.com/0nBdiTm.png)

![](http://i.imgur.com/jRCo6BZ.png)

Now, it's stopped detecting the edge, but it isn't getting the plates all that well... So decrease the 'saturation' again to detect the plate better. Once it's latched onto the plate, you can make the thresholds more generous to detect the plates well:

![](http://i.imgur.com/RBfW77e.png)

![](http://i.imgur.com/rscWY5L.png)

3. Once the plates are being detected well, the rest is reasonably easy. Play around with the thresholds for blue and yellow to make sure they're detected. Vision only searches within the plate for blue and yellow pixels, so don't worry if it detects some of the pixels below the plate. I suggest using the 'hue' value to find blue and yellow.

4. Next find the dots on the robots similarly to how you found blue and yellow. This time, use the 'value' slider to find the dot pixels. You can check 'show robot directions' to draw the vectors of where the robots are facing.

5. Find the ball using red and green values.

6. Finally, save your configuration by clicking 'Save thresholds' on the 'general settings' tab. Next time you run vision, it should remember your settings and be much faster to set up!

Next time you run, if it doesn't work straight away, run quickly through these points to check each thing is working. It's probably a problem with detecting the plates. I hope this helps!
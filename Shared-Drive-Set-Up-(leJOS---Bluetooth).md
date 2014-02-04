LEJOS How To Guide 2014


Stage 1 Setting Up LeJOS Files
----------------------------

Open terminal on a DICE terminal
Run: gedit ~/.bashrc

Copy and paste the following into the file and save it:

export BASE=/group/teaching/sdp/sdp6
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$BASE/bluetooth
export PATH=$PATH:$BASE/bin
export CLASSPATH=$CLASSPATH:$BASE/lib/pc/3rdparty


Stage 3 Linking your Device Via Bluetooth
-----------------------
Plug in your bluetooth dongle.

Rightclick on the bluetooth sign in your toolbar this will either be in the top right or bottom right of your screen.
In this menu select "Set Up New Device".
Then click "Forward"
Then before doing anything on the next screen, ensure you brick is on and that the bluetooth on it is on.
Then navigate to the bluetooth menu on it then on this menu navigate to pin. This should show a 4-digit number.
Now on the computer before clicking anything else on the device search tab click on pin options and select "Custom Pin" and type in the pin that is on your brick (CURRENTLY 1234). Then click close. Now select the name of your brick in the device list. The name of your brick can be found my navigating to the home menu of your brick and looking at the top of the screen.
Then press forward.

Stage 4 Connecting Using NXJ commands for First time
----------------------------
Now open up a terminal in (or navigate to) /group/teaching/sdp/sdp6/bluetooth/bin

Run: ./nxjbrowse
this should open up a window (this may take a while) with a list of bricks. Select your brick and click "Connect" at the bottom.
This UI allows you to manage the files on your Brick.
You can also find a list of other nxj commands on the LeJOS website.

Any problems speak to Andy - the folder in groups/teaching/sdp/sdp6 should contain all the libraries for bluetooth to work correctly. Problems are likely to be connected to the class and library paths - check this first. 
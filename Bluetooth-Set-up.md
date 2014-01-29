LEJOS How To Guide 2014

New postby gde » Tue Jan 21, 2014 3:24 pm
LeJOS - Java - How To Guide for Setting up and Connecting


Stage 1 Setting Up LeJOS Files
----------------------------

Go to http://sourceforge.net/projects/lejos/files/lejos-NXJ/ and download the latest version (Click the link next to looking for the latest version?)

Extract the leJOS_NXJ_0.9.1beta-3.tar.gz file into your home directory

Rename this folder bluetooth

Open terminal on a DICE terminal

Run: cp /usr/lib64/libbluetooth.so.3.8.0 ~/bluetooth/libbluetooth.so
this should copy the libbluetooth file into your new bluetooth file

Run: gedit ~/.bashrc

Copy and paste the following into the file and save it:

export BASE=~/filepathtofoldercontainingbluetooth/
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$BASE/bluetooth
export PATH=$PATH:$BASE/bin

A note on the file-path part on the top. If your bluetooth file is in your home directory then just leave the top line as:
export BASE=~/

otherwise if for example you have the bluetooth folder in your SDP folder , the top line would read :
export BASE=~/SDP/

This code adds leJOS to your Path and get the bluetooth.so file

Stage 2 Flashing your brick with the latest Firmware
-----------------------------
The latest firmware version is 0.9.1

This should be flashed onto your brick. There are guides online as to how to do this. If you want it done quickly go and see Garry Ellard.

Stage 3 Linking your Device Via Bluetooth
-----------------------
Plug in your bluetooth dongle.

Rightclick on the bluetooth sign in your toolbar this will either be in the top right or bottom right of your screen.
In this menu select "Set Up New Device".
Then click "Forward"
Then before doing anything on the next screen, ensure you brick is on and that the bluetooth on it is on.
Then navigate to the bluetooth menu on it then on this menu navigate to pin. This should show a 4-digit number.
Now on the computer before clicking anything else on the device search tab click on pin options and select "Custom Pin" and type in the pin that is on your brick. Then click close. Now select the name of your brick in the device list. The name of your brick can be found my navigating to the home menu of your brick and looking at the top of the screen.
Then press forward.

Stage 4 Connecting Using NXJ commands for First time
----------------------------
Now open up a terminal in bluetooth/bin

Run: ./nxjbrowse -n 'NameOfBrick'
this should open up a window (this may take a while) with a list of bricks. Select your brick and click "Connect" at the bottom.
This UI allows you to manage the files on your Brick.
From now on your should be able to just use the command ./nxjbrowse and it will show a list of all possible bricks to connect to.
You can also find a list of other nxj commands on the LeJOS website.

## TO BE UPDATED. PLEASE KEEP ALL CODE LOCAL FOR NOW. ##

**Git** is the distributed version control and source code management system, which will be using for our project. 

**Github** is the web-based hosting service, which uses the Git system. 

The idea behind Git is simple - keeping your files safe, while allowing collaboration with others. All of the code you write will be available to the rest of the team. 

# Setting up Git

If you don't have Git set up on your computer yet, follow these instructions: 
* Open a terminal window
* Type the command: _git config --global user.name "username"_ where username is replaced by your github username.
* Type the command: _git config --global user.email "useremail"_ where useremail is replaced by your github (university) email.

If you do have Git set up on your computer, but want to set up a different username and email with it, once you clone your repository you will be able to make these changes locally for that repository, by using the same commands as above, but omitting the "--global" option. 

# Setting up a local repository

The remote repository is already set up (this is what you see on the Github SDP page). What you need to do now, is make this available locally on your computer. Once you have set up your Github account and have been added to the repository, you have to **clone** the repository. To do this, follow these instructions:
* Open the terminal window and change to the directory where you will want to keep your code. I suggest making a directory called _repositories_, where you can store all of your repositories. 
* If you are on DICE, within that directory type the command _git clone https://username@github.com/kubakaszyk/sdp.git_ where username is replaced by your github username.
* If you are working on your own computer, you likely have a newer version of git. Type _git clone https://github.com/kubakaszyk/sdp.git_ 
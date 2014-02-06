# PLEASE KEEP ALL CODE LOCAL FOR NOW. I WILL SET UP THE INITIAL CODE AS A PROJECT THAT CAN EASILY BE IMPORTED INTO ECLIPSE. #

**Git** is the distributed version control and source code management system, which will be using for our project. 

**Github** is the web-based hosting service, which uses the Git system. 

This is the official git tutorial: [http://git-scm.com/docs/gittutorial](http://git-scm.com/docs/gittutorial). This is probably a bit clearer than what I wrote up, but please read mine as well, as there are a few things specific to our project here.

The idea behind Git is simple - keeping your files safe, while allowing collaboration with others. All of the code you write will be available to the rest of the team. 

## Setting up Git

If you don't have Git set up on your computer yet, follow these instructions: 
* Open a terminal window
* Type the command: _git config --global user.name "username"_ where username is replaced by your github username.
* Type the command: _git config --global user.email "useremail"_ where useremail is replaced by your github (university) email.

If you do have Git set up on your computer, but want to set up a different username and email with it, once you clone your repository you will be able to make these changes locally for that repository, by using the same commands as above, but omitting the "--global" option. 

## Setting up a local repository

The remote repository is already set up (this is what you see on the Github SDP page). What you need to do now, is make this available locally on your computer. Once you have set up your Github account and have been added to the repository, you have to **clone** the repository. To do this, follow these instructions:
* Open the terminal window and change to the directory where you will want to keep your code. I suggest making a directory called _repositories_, where you can store all of your repositories. 
* If you are on DICE, within that directory type the command _git clone https://username@github.com/kubakaszyk/sdp.git_ where username is replaced by your github username.
* If you are working on your own computer, you likely have a newer version of git. Type _git clone https://github.com/kubakaszyk/sdp.git_ 

## Pulling from a remote to a local repository. 

This updates your local repository with any new code. Use the command _git pull_.

## Pushing code from local repository to remote repository

This updates the remote repository with new code from the local repository. 
First, select the files you wish to upload using _git add **filename**_. To add all files in the current directory use _git add **.**
Next, type _git commit -m 'comment'_. The comment should include a few words about what you are uploading.
Finally, type _git push origin **remotebranch**_. Don't actually type **remotebranch** here, I'll explain what I mean when I write about branching. 

## Branching 

A branch is a copy of the repository, which can be local, remote, or usually both. The main branch is called **master**. **Never work directly in the master branch!** Each team/area will be working within a separate branch. For now there will be two branches - **vision** and **robot**. Each person will have to set up a new branch as well for themselves every time they want to start work on a new feature. For example, I am working on vision, so I will start within the vision branch. I want to add detection for the ball, so from the vision branch, I will create a new branch called balltracker. I will do this by typing _git checkout -b balltracker_. The _checkout_ command is used to switch branches. The _-b_ specifies that I am creating a new branch. You can switch between branches using _git checkout **branchname**_. All the code you push will be pushed to the remote branch, which will be created with the same name. This is what I mean by **remotebranch** in the above section.

**Edit:** The first time you create a new branch do: *git push origin branchname* to push it to github.

## Merging branches

Once you are satisfied with the code in your current branch, you can merge it with master. To do this, switch to the master branch, and pull the latest version to your current repository. Then type _git merge **branchname**_, where **branchname** is the name of the branch you were working on. This *should* automatically be pushed to the master branch in the remote repository. 
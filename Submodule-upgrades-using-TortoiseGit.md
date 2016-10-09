#What is TortoiseGit
TortoiseGit provides a GUI extension for Git, within Windows, and installs itself within the Windows File Explorer. This allows Windows File Explorer to access a Git repository. TortoiseGit commands are accessed using the file explorer's popup window.

##TortoiseGit Revision Graph
This provides a graphical view of a GIT repository. This view is of particular importance when multiple repositories for the same project are viewed, because it shows the relationship between the various branches from various developers.

All connected branches are shown in a **PALE PINK** colour. All tags are in **YELLOW**. The working repository (where the actual files can be seen on the local machine) will be highlighted in **RED**. Switching branches in the repository creates active non working branches. These branches are represented in **GREEN**.

Using the Revision Graph, TortoiseGit allows quick branch switching between active working and nonworking branches.

#Upgrading a Sub module
1. Locate the sub module folder within your project.
2. Using the TortoiseGit Revision Graph, locate the master branch.
3. If this is not the working repository, switch to this branch.
4. Using Git Sync, synchronise to the master branch.
5. Confirm that the master branch is in sync to the remote branch.
6. Commit the change in the main project, as this will reflect as a change to the main project.

##Encountered Sub module Problems
This can occur where remote a remote branch is reconfigured within structure of their project. This can be resolved as follows:

1. Assuming we are on the master branch using the Git Show Log
2. Locate a known good tag or commit point.
3. Perform a **Reset "master" to this** as a hard reset.
4. Using Git Sync, synchronise to the **remote** master branch.
5. Confirm that the master branch is in sync to the remote branch.


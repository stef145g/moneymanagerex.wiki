In this topic we assume that we have installed Git and TortoiseGit.

## Obtaining a Project Repository
To obtain an established project such as moneymanagerex we would do the following:

1. Create a folder that will hold the Git project
   * example: c:\mmex
2. Selecting this folder within windows file explorer, use the command: **Git Clone...**
3. In the dialog we provide:
   * The URL of the project
   * The directory of the project. This will be automatically be populated with the name of the project in your selected folder.
4. Select the **Recursive** checkbox.
   * This will also install any repositories used by the main project known as **Submodules**.

This will result in a copy of the remote repository downloaded to our machine. Files contained in the .git folder should not be touched as these files hold the git repository information maintained by Git/TortoiseGit for this project.

## Making changes to our copy of the project
Any file within the project can now be modified accordingly. If we want to keep this change, we would use the TortoiseGit command: **commit..**

We can continually keep making small changes and using the **commit** command to save these changes. We could end up having many changes that Git/TortoiseGit has kept track of. If we wanted to combine all these small changes to a single change we would do the following:

1. Use the command: **Git Show Log**
2. Select the commit point that we made our first commit.
3. Use the command: **Reset "BRANCH" to this...**
   * Where BRANCH represents the name of the branch being used.
4. Use the **Mixed** option
   * This will restore the commit points leaving our cumulative changes in our project
5. Commit the changes now as a single commit.
   * This hides any experimentation and mistakes we may have made before.
6. Now that we are happy with our completed work, we can submit these changes to the main project.

## Submitting our work to the main project.
Most projects are write protected so we cannot directly push changes to the main project. To overcome this we need our own reference repository where we can **push** our changes to our reference repository. Within GitHub, we would use the GitHub command **Fork** to obtain our own copy of the reference repository. We could also create our own reference on our local machine.

## Creating our own local reference
1. Create a separate folder on our machine with a .git extension
   * example: c:\mmex.git
2. Selecting this folder within 'Windows File Explorer' use the command: **Git Create repository here...**
   * This will add all the reference files for a bare repository

## Setting up multiple references
1. Selecting our project, use the TortoiseGit command: **Settings**
2. Selecting the **Git/Remote** page we can see the original link that the project was obtained.
   * Now we can create a link to our local reference repository.
3. Add our new folder path as the URL and giving our Remote a unique name. Example:
   * Remote = mmex_local
   * URL = c:/mmex.git
4. We also need a link to our project on GitHub that will give us write access
   * We could use our user name as the remote name to our GitHub account or use the standard naming convention as **upstream** for the main project and **origin** for our GitHub copy.

## Synchronising our work to other repositories
1. Selecting our project, use the TortoiseGit command: **Git Sync...**
   * This provides us with a variety of options
2. Using the **Manage** button we can select the name of our required remote URL
3. Using the reference we have write access to, we use the command **push**
   * Example: we select our remote as mmex_local and **push** our commits.
4. With multiple repositories it is good to use the TortoiseGit command: **Revision Graph**
   * This gives us a graphical representation and linkage of the various repositories.

If our graph does not show us a single link to the repository we want to save to, it is best that we perform a **Fetch and Rebase** against the repository we want to push our changes to. This way we ensure that the changes are fully compatible with the remote. Now we can **push** our changes to our **mmex_local** and GitHub **origin** branches. **Fetch and Rebase** collects all the changes that we have made and places them at the front/top of the link chain forming a single link chain. It also allows us to fix any conflicts that may occur between the branches.

When the branches become out of line, that is the push does not work after performing a **Fetch/Rebase**, the option **Force** must be used. This will reconfigure the linkage on our repository. For this reason it is good to have a local repository that we can test our changes before sending them upstream to GitHub.

Within GitHub, because we generally do not have **push** access to the main project, we create a **pull request** from our **forked** repository to the master project repository. This will then be evaluated and processed accordingly.

To update all branches of the project it is best to perform a **Remote Update**, followed by a **Pull** against the **upstream** branch. This keeps everything in order.

When creating a patch or adding new functionality to an existing project, it is possibly a good idea to add these to a separate branch and using the commit/fetch-rebase options to maintain the changes. This in time becomes a personal choice.

End of Document.

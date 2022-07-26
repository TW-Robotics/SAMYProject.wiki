The SAMY project is split into multiple git repositories. These are:

[SAMYCore](https://github.com/TW-Robotics/SAMYCore)

[SAMYPlugins](https://github.com/TW-Robotics/SAMYPlugins)

[SAMYPlugins_Templates](https://github.com/TW-Robotics/SAMYPlugins_Templates)

[SAMYControl](https://github.com/TW-Robotics/SAMYControl)

To run the example UseCases you need to clone SAMYCore, SAMYPlugins (UR5) and SAMYControl.

To clone a repository you first have to install git:
- on Ubuntu run `sudo apt install git`
- on Windows you can download git for Windows here https://gitforwindows.org/

To be able to clone private repositories (some of the SAMY repositories are private) you have to setup a ssh key. Here is described how to do that: [Generate SSH key for Github](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

Then open a terminal and run `git clone <address of repo>`
You get the address of a repo by opening the github page of that repo and then click on `Code` the selectiong `SSH` and then copy the address to your clipboard.

![image](https://user-images.githubusercontent.com/77610858/180955790-4cbedfbd-e656-46f1-8a8b-24b528035435.png)

If you want to clone all repos at once you can do that by cloning the SAMYProject repositorie with `git clone --recursive git@github.com:TW-Robotics/SAMYProject.git`. 

# Git for Windows
If you are using git on windows you may get the error `invalid path: ... `. To fix this, open a command line and type `git config --global core.protectNTFS false`.

The SAMY project is split into multiple git repositories. These are:

[SAMYCore](https://github.com/TW-Robotics/SAMYCore)

[SAMYPlguins](https://github.com/TW-Robotics/SAMYPlugins)

[SAMYPlugins_Templates](https://github.com/TW-Robotics/SAMYPlugins_Templates)

[SAMYControl](https://github.com/TW-Robotics/SAMYControl)

[SAMYConfigEditor](https://github.com/TW-Robotics/SAMYConfigEditor)

To run the example UseCases you need to clone SAMYCore, SAMYPlugins, SAMYControl and SAMYConfigEditor.

To clone a repository you first have to install git:
- on Ubuntu run `sudo apt install git`
- on Windows you can download git for Windows here https://gitforwindows.org/

To be able to clone private repositories (some of the SAMY repositories are private) you have to setup a ssh key. Here is described how to do that: [Generate SSH key for Github](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

Then open a terminal and run `git clone <address of repo>`
If you want to clone all repos at once you can do that by cloning the SAMYProject repositorie with `git clone --recursive git@github.com:TW-Robotics/SAMYProject.git`. 

# Git for Windows
If you are using git on windows you may get the error `invalid path: ... `. To fix this open a command line and type `git config core.protectNTFS false`. This has to be done for every repository.

# BPMNbasedController example
![image](https://user-images.githubusercontent.com/77610858/172862107-c53bc19d-30c3-4b3a-b16c-d9e0bb4835ad.png)

## Cloning the repositories
The first step is to clone the repositories SAMYCore, SAMYControl, SAMYPlugins and SAMYUseCases.

[Here](https://github.com/TW-Robotics/SAMYProject/wiki/Clone-repositories) is described how to do that.

## Building the docker images
Follow the guide [here](https://github.com/TW-Robotics/SAMYProject/wiki/Build-Docker-containers) to build the docker images for the SAMYCore, the BPMNbasedController and the UR5 Plugin.
## Installing UR5 simulation
The example uses the UR5 Robot. How to install the UR5 simulation is described [here](https://github.com/TW-Robotics/SAMYProject/wiki/UR5-simulation).
## Editing the config files
In the repository SAMYUseCases is a folder called BPMNControllerTestUseCase, where all config files and the docker-compose.yaml file are stored.
The only config file you need to edit is the RobotConfiguration.yaml. Here you have to change the IP address of the robot.
## Starting the example
You first have to start the UR5 simulation by starting the virtual machine with Virtualbox. The simulation program URSim starts automatically.  You can get the IP address of the robot by clicking on the `About` button (or the UR logo in the top left corner). To see if the robot is moving click on `Program Robot` and then select the tab `move`. 
The whole SAMY pipeline can now be started with the command `docker-compose up`. You have to be in the same folder where the docker-compose.yaml file is located. The docker compose file for the example is in the SAMYControl repository. 
The robot should now move.

To get a better understanding on how the SAMY framework works you can start each component in a separate window. To do that you have to add the name of the component to the `docker-compose up` command. In this example there are three components that can be started with:
- `docker-compompose up core`
- `docker-compose up ur5`
- `docker-compose up controller`

# Editing the config files
![SAMYConfigurationFiles](https://user-images.githubusercontent.com/77610858/183582375-2a5f271f-03d1-4e12-855d-fbe5a2c12f39.png)

There are 4 config files that need to be edited:
- DataBaseFile.yaml
- InformationSources.yaml
- RobotsConfiguration.yaml
- Skills.yaml

If you are using Windows to edit the config files, do not use the standard Windows editor. This will lead to corrupt files that SAMY can no longer read!

## DataBaseFile.yaml
This file aims to allow users loading information about CONSTANTS that are fixed and known in a system. For example, these constants could be certain locations within a factory or laboratory, known grab poses for certain objects, certain configuration values, etc.
For each given element in this file, a variable node of the given data type will appear in the SAMYCore as a children of the DataBase object node. The value of this node will be set to the value given in this file at launch time of the SAMYCore. 
The elements in this file can use all CRCL data types, all the OPC UA standard DataTypes and all of the OPC UA robotics specification DataTypes. Some examples are in the config files in the [SAMYControl](https://github.com/TW-Robotics/SAMYControl.git) repository (the BPMNbasedController branch). 
### Rotation Matrices
CRCL uses rotation matrices to represent rotations. A CRCL-Command that has a orientation as a parameter stores the X and Z Axis of a rotation matrix. 

![image](https://user-images.githubusercontent.com/77610858/180972920-898b1ae6-1a96-444f-b537-51535db9a397.png)


## InformationSources.yaml
This file aims to allow users modeling DYNAMIC variables that change during runtime. It also allows "clustering" together related information and pseudomodelling unknown data types by grouping different variables (with different data types) together as children of the same object node. Its main purpose usually will be introducing into the system information coming from sensors or computations, and enable exchange of information between plugins.

For example, one could use a camera with a certain algorithm that computes a pose a robot should move to, that also requires an additional boolean indicating wether the current computed value satisfies certain accuracy threshold and should be used. For this purpose, one can create an InformationSource called `CameraPose` like this:
``` yaml
InformationSources:
  - InformationSource:
      InformationSourceName: "CameraPose"
      DataTypes:
             - CRCL_PoseDataType
             - Boolean
```
The object node "InformationSources" will have one children called "CameraPose". For each data type in the array of data types, the "CameraPose" will have two variable children (CameraPose_0 and CameraPose_1) with the given data type (with the corresponding ordering). Currently the supported data types in this file include all CRCL data types, all the OPC UA standard DataTypes and all of the OPC UA robotics specification DataTypes.

The information sources could also be used for example for achieving certain degree of coordination between two scripted skills, where they use a node among the information sources as communication mechanism. For example, imagine two agents should execute alternatively a certain loop of operations. They could use one boolean information source to indicate each other that they have finished its current loop iteration, so the other agent can proceed with its loop iteration.

## RobotsConfiguration.yaml
In the RobotsConfiguration file you tell the SAMYCore what machines are available. You can also add configurations for the individual machines that the plugins for that machine can access. Here is an example for a robot:
``` yaml
Robots:
  - Robot:
      Name: RobotUR5
      ID: 1234
      Skills:
        - MoveSkill
        - GripperApproach
        - GripperAttach
      Address: "10.0.0.27"
      Workobject:
        - -0.12
        - -0.4
        - 0.15
        - 0.0
        - 0.0
        - -1.57
```
Each machine has to have a name, an ID and a list of skills this machine supports. There can be any other fields that the specific plugin uses.

## Skills.yaml
Here you can define what skills are available and what CRCL commands the skills have. There are two types of skills, fundamental skills and complex skills. Fundamental skills consists only of CRCL commands, complex skills consist of CRCL commands and previously defined fundamental or complex skills. Here is an example for some skills:
``` yaml
FundamentalSkills: # Fundamental skills are only composed by CRCL commands
   - FundamentalSkill:
         SkillName: GripperApproach
         CRCLCommands:
             - MoveTo
   - FundamentalSkill:
         SkillName: GripperAttach
         CRCLCommands:
             - MoveTo
             - MoveTo
             - SetEndeffector   
ComplexSkills: # Complex Skills can use CRCL commands, previously defined fundamental and complex skills
  - ComplexSkill:
      SkillName: PickSkill
      CRCLCommands_And_PreviousSkills:
        - GripperApproach # Move robot to start position
        - GripperAttach # Pick part
```
## BPMNbasedController_Configuration_File.yaml
The bpmn-controller needs to know at which state the plugin is ready to receive a new command. This can be defined in the BPMNbasedController_Configuration_File.yaml file. Here is an example: 
``` yaml
States:
  RobotUR5_Ready:
    key: Robot_RobotUR5_CurrentState
    type: String
    values:
     - Ready
  Start_Ready:
    key: Robot_RobotUR5_CurrentState
    type: String
    values:
     - Ready
```
The first block tells the controller that a plugin with the name RobotUR5 is ready when the state has the value Ready. This block remains the same for each plugin, only the name for the plugin needs to be changed. The format for the name of the block is `<name of the plugin>_Ready` The format for the key is `Robot_<name of the plugin>_CurrentState` The next block tells the controller when he can start to run. In this case he waits for the RobotUR5 to reach the state `ready`.

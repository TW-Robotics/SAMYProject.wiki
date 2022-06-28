# Implementing a new UseCase
When creating a new UseCase it is advised to start with the configuration of the example UseCase. To do that create a new folder for your UseCase and copy the samyConfigFiles folder and the docker-compose.yaml file from the [SAMYControl](https://github.com/TW-Robotics/SAMYControl.git) (the BPMNbasedController branch) repository in that folder. 

Implementing a new UseCase takes 5 steps:
  1. Creating SAMYPlugins for every machine that will be used 
  1. Package them as Docker images
  1. Edit the configuration files
  1. Create the BPMN diagram 
  1. Write a docker-compose file to start the UseCase

How to create SAMYPlugins is described [here](https://github.com/TW-Robotics/SAMYProject/wiki/Write-a-new-Python-based-plugin) (Python) and [here]()(C++).\
How to create Docker images is described [here](https://github.com/TW-Robotics/SAMYProject/wiki/Build-Docker-containers).\
How to install and use the SAMY-BPMN Editor is described [here](https://github.com/TW-Robotics/SAMYProject/blob/main/Documentation/SAMY-BPMN_Editor_Anleitung.pdf).

## Editing the config files
There are 4 config files that need to be edited:
- DataBaseFile.yaml
- InformationSources.yaml
- RobotsConfiguration.yaml
- Skills.yaml

### DataBaseFile.yaml
This file aims to allow users loading information about CONSTANTS that are fixed and known in a system. For example, these constants could be certain locations within a factory or laboratory, known grab poses for certain objects, certain configuration values, etc.
For each given element in this file, a variable node of the given data type will appear in the SAMYCore as a children of the DataBase object node. The value of this node will be set to the value given in this file at launch time of the SAMYCore. 
The elements in this file can use all CRCL data types, all the OPC UA standard DataTypes and all of the OPC UA robotics specification DataTypes. Some examples are in the config files in the [SAMYControl](https://github.com/TW-Robotics/SAMYControl.git) repository (the BPMNbasedController branch). 

### InformationSources.yaml
This file aims to allow users modeling DYNAMIC variables that change during runtime. It also allows "clustering" together related information and pseudomodelling unknown data types by grouping different variables (with different data types) together as children of the same object node. Its main purpose usually will be introducing into the system information coming from sensors or computations, and enable exchange of information between plugins.

For example, one could use a camera with a certain algorithm that computes a pose a robot should move to, that also requires an additional boolean indicating wether the current computed value satisfies certain accuracy threshold and should be used. For this purpose, one can create an InformationSource called `CameraPose` like this:
```
InformationSources:
  - InformationSource:
      InformationSourceName: "CameraPose"
      DataTypes:
             - CRCL_PoseDataType
             - Boolean
```
The object node "InformationSources" will have one children called "CameraPose". For each data type in the array of data types, the "CameraPose" will have two variable children (CameraPose_0 and CameraPose_1) with the given data type (with the corresponding ordering). Currently the supported data types in this file include all CRCL data types, all the OPC UA standard DataTypes and all of the OPC UA robotics specification DataTypes.

The information sources could also be used for example for achieving certain degree of coordination between two scripted skills, where they use a node among the information sources as communication mechanism. For example, imagine two agents should execute execute alternatively a certain loop of operations. They could use one boolean information source to indicate each other that they have finished its current loop iteration, so the other agent can proceed with its loop iteration.

### RobotsConfiguration.yaml
In the RobotsConfiguration file you tell the SAMYCore what machines are available. You can also add configurations for the individual machines that the plugins can access. Here is an example for a robot:
``` 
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

### Skills.yaml
Here you can define what skills are available and what CRCL commands the skills have. There are two types of skills, fundamental skills and complex skills. Fundamental skills consists only of CRCL commands, complex skills consist of CRCL commands and previously defined fundamental or complex skills. Here is an example for some skills:
```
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

## Creating the BPMN diagram
Here is a guide on how to work with the [SAMY-BPMN editor](https://github.com/TW-Robotics/SAMYProject/blob/main/Documentation/SAMY-BPMN_Editor_Anleitung.pdf). When creating your diagram there are some things to keep in mind:

Each process relates to a skill that is going to be executed. 
When creating the BPMN diagram each process name has to follow a naming convention. The name has to start with the name of the plugin that will run the skill, followed by a `:` and the name of the skill. Here is an example: `RobotUR5:MoveToSkill`. In this example the name of the plugin is `RobotUR5` and the name of the skill is `MoveToSkill`.

Most skills will need some parameters to run. In the SAMY framework each parameter gets a name. With this name you can tell the skill which parameters to use. At the moment you can not specify the name of the parameters used by the skill in the BPMN editor. This needs to be added manually to the XML file generated by the BPMN editor.

### Add the parameter names to the BPMN diagram
To add the name of the parameters you have to find the definition of the process in the diagram file and add a line to it. 
Here is an how the definition of the above example looks like in the diagram file:
```
  <SamyBpmnModel:Process id="place_id_4" name="RobotUR5:MoveToSkill">
    <incoming>trans_id_3</incoming>
    <outgoing>trans_id_21</outgoing>
  </SamyBpmnModel:Process>
```
The line you have to add looks like this:
```
<param key='1'>MoveToHome</param>
```
Here the name of the parameter as defined in the DataBaseFile is `MoveToHome`. If your skill has multiple parameters you have to add one line for each parameter in the same order as they appear in the skill. The key needs to be incremented as well. Here is how the finished example looks:
```
  <SamyBpmnModel:Process id="place_id_4" name="RobotUR5:MoveToSkill">
    <incoming>trans_id_3</incoming>
    <outgoing>trans_id_21</outgoing>
    <param key='1'>MoveToHome</param>
  </SamyBpmnModel:Process>
```


## Writing the docker-compose file




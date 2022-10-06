# Writing your first SAMY Plugin

This guide will show you how to write a new SAMY plugin with the Python version. It will also explain how to test your plugin by sending a skill manually with the SAMYCore.

# Creating a virtual environment

The first step is to create a virtual environment with virtualenv. This is not strictly necessary but it is recommended.

- Create a project folder.
- Linux:
	- Install virtualenv with `pip3 install virtualenv`
	- Create a virtual environment with: `python3 -m venv venv`
	- Activate the virtual environment with `source venv/bin/activate`
- Windows: 
	- Install virtualenv with `pip install virtualenv`
	- Create a virtual environment with: `python -m venv venv`
	- Activate the virtual environment with `.\venv\Scripts\activate`

# Install the samyplugin package

- Install some dependencies with \
Ubuntu: \
`pip3 install numpy math3d scipy ipython pypubsub python-dateutil pytz lxml cryptography` \
Windows: \
`pip install numpy math3d scipy ipython pypubsub python-dateutil pytz lxml cryptography`
- The latest version of the samyplugin package is in the dist folder of the [SAMYPlugin_Templates](https://github.com/TW-Robotics/SAMYPlugins_Templates) repository. Copy the file `samyplugin-0.2-py3-none-any.whl` from the dist folder into a folder named `pip` in your project directory.
- Then install the package with `pip3 install pip/samyplugin-0.2-py3-none-any.whl`

# Create the main file

Create a new file called `main.py`. \
Add those lines:

``` python
import sys
from samyplugin import Plugin

if __name__ == "__main__":

    plugin_object = Plugin()

    if len(sys.argv) < 3:
        print("To few arguments:")
        print("\"address of SAMYCore\" \"RobotName\" Optional: \"Path to settings\"")
        sys.exit(1)
    elif len(sys.argv) == 4:
        plugin_object.set_settings_path(sys.argv[3])
    elif len(sys.argv) > 4:
        print("To many arguments:")
        print("\"address of SAMYCore\" \"RobotName\" Optional: \"Path to settings\"")
        sys.exit(1)

    plugin_object.connect_to_core(sys.argv[1], 4840)
    plugin_object.get_information_source_nodes()
    plugin_object.subscribe_to_core(sys.argv[2])

    plugin_object.disconnect_core()
```

Now lets explain what happens in each line. First an instance of the Plugin object is created.

`plugin_object.connect_to_core(sys.argv[1], 4840)` connects to the SAMYCore using the address given as a command line parameter. The first argument is the IP-address of the core, the second the port that is used by the OPCUA server of the core. The port can be defined in the config files of the SAMYCore.  
`plugin_object.subscribe_to_core(sys.argv[2])` starts the subscription to the SAMYCore. The argument is the name of the robot as defined in the config files of the SAMYCore. The process will remain in this method, waiting for commands, until the user exits the plugin.  
`plugin_object.disconnect_core()` closes the subscription with the SAMYCore.

# Create your robot object

Now you have to create the object that is going to represent your device. In this tutorial we will create a simple object that prints the data of a moveTo command that the SAMYCore sends.

- Create a file called `robot.py` and add those lines:

``` python
from pubsub import pub
from samyplugin import CRCL_DataTypes

class SAMYRobot():
    def __init__(self, robot_settings_):
        self.robot_settings = robot_settings_
        pub.subscribe(self.print_move_to, "MoveTo")

    def print_move_to(self, data):
        print(data)
```

#### The important lines are:

``` python
from pubsub import pub
```

This imports a package that implements the publisher subscriber model. This is used to subscribe methods to the CRCL Topics.

``` python
pub.subscribe(self.print_move_to, "MoveTo")
```

Here a new subscription is created. The first argument is the method that will be called. The Second is the Topic. There is a topic for each CRCL-Command with the same name as the command. At the end of this guide is a list of all CRCL commands.

``` python
def print_move_to(self, data):
```

This is the function that is called whenever the plugin receives a MoveTo command from the core. The functions for the subscriptions can only have one argument besides `self`, named `data` in this example. In the `data` variable is the data of the CRCL command. In this case it is a `MoveToParametersSetDataType`. The structure of the data follows the CRCL specification ([https://github.com/usnistgov/crcl/blob/master/schemas/CRCLCommands.xsd](https://github.com/usnistgov/crcl/blob/master/schemas/CRCLCommands.xsd)). An easy way to figure out what data is included is to just print the data to the console.

# Create an instance of robot object

The only thing left to do is to create an instance of a robot object in the main function. For this we have to import the Robot object in the `main.py` file with:

``` python
from robot import SAMYRobot
```

Get the robot settings from the config files with:

``` python
robot_settings = plugin_object.get_robot_settings(sys.argv[2])
```

and then create the instance with:

``` python
robot_object = SAMYRobot(robot_settings)
```

The final `main.py` file looks like this:

``` python
import sys
from samyplugin import Plugin
from robot import Robot

if __name__ == "__main__":

    plugin_object = Plugin()

    if len(sys.argv) < 3:
        print("To few arguments:")
        print("\"address of SAMYCore\" \"RobotName\" Optional: \"Path to settings\"")
        sys.exit(1)
    elif len(sys.argv) == 4:
        plugin_object.set_settings_path(sys.argv[3])
    elif len(sys.argv) > 4:
        print("To many arguments:")
        print("\"address of SAMYCore\" \"RobotName\" Optional: \"Path to settings\"")
        sys.exit(1)


    robot_settings = plugin_object.get_robot_settings(sys.argv[2])
    robot_object = SAMYRobot(robot_settings)

    plugin_object.connect_to_core(sys.argv[1], 4840)
    plugin_object.get_information_source_nodes()
    plugin_object.subscribe_to_core(sys.argv[2])

    plugin_object.disconnect_core()
```
# Sending data to the SAMYCore

The line `plugin_object.get_information_source_nodes()` reads all the information sources available in the SAMYCore and make them available for the robot\_object. For example lets write a CRCL\_Pose to the SAMYCore. The first thing we have to do is edit the configuration for the SAMY\_Core to add a information source with the type CRCL\_PoseDataType. In the config files folder there is a `InformationSources.yaml` file. 
To create a new information source we add this to the config file:

``` yaml
  - InformationSource:
      InformationSourceName: "SuperPose"
      DataTypes:
             - CRCL_PoseDataType
```

You can see that it has a name and a datatype, witch is `CRCL_PoseDataType`. The name will be used to identify it from the plugin and we have to make sure that the data we write in the information source has the same datatype. 
When changing information sources the SAMYCore needs to be restarted. We now want that, when we receive a MoveTo command, we write a pose to the information source. For that we have to add these lines to our `print_move_to` method:

``` python
camera_pose = CRCL_DataTypes.CRCL_PoseDataType()
camera_pose.point.x = 100
pub.sendMessage("write_information_source", name="SuperPose", data=camera_pose)
```

Here we create an object of CRCL_PoseDataType, then assign it the x value 100. Then we send a message to the topic `write_information_source` with the name of the information source and the data. The `samyplugin` module will write the data in the SAMYCore OPCUA server. To see if it worked navigate to the `InformationSources` object in UA-Expert, unfold it and drag the `SuperPose` node into the `Data Acess View`. You can then see the values by double-clicking the Value field.

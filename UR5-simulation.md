# UR5 Simulation
To run the UR5 simulation we need to install virtualbox and import a virtual machine that has URSim installed. URSim is the robot simulation program provided by Universal Robots.

## Install Virtualbox and URSim

VirtualBox is needed to run the simulation for the UR Robot.

[https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

For simulating the UR Robot there is an exported virtual machine that has URSim pre-installed. The image can be downloaded [here](https://cloud.technikum-wien.at/s/FHQXsmbNMsCaXNm) (FH Technikum Cloud). To use this image we have to import the image by clicking on `Tools` and then `Import`:  
**The password for the virtual machine is `samy`** 

![image](https://user-images.githubusercontent.com/77610858/172793946-0fac1c9a-9abb-4ba3-9665-a043b1e249b0.png)

Once the import is finished, we can start the virtual machine. URSim will start automatically, loading the UR5 robot. When URSim is running click on `About`. In the window that will open we can see the IP address of the robot. We will need that address later.

![image](https://user-images.githubusercontent.com/77610858/172794774-66fbe5df-6a3a-4653-84f7-9aef66e73499.png)

If the IP address only shows 0.0.0.0 then you need to switch the network mode for the virtual machine to `host-only`. To do that you have to open the settings of the virtual machine. 

![image](https://user-images.githubusercontent.com/77610858/180957773-e9e6a4ae-7914-42c0-b171-529df8ecb629.png)

Then got to the `Network` tab and choose `Host-only Adapter`.

![image](https://user-images.githubusercontent.com/77610858/180958031-cfc8abe0-e482-4bb0-b7d1-5ab65073923a.png)


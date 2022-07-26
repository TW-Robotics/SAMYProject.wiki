# Install Docker
Follow the official Docker install guide:
  - for [Ubuntu](https://docs.docker.com/engine/install/ubuntu/#set-up-the-repository)
  - for [Windows](https://docs.docker.com/desktop/windows/install/) 

Make sure you also follow the post installation steps for [Linux](https://docs.docker.com/engine/install/linux-postinstall/).
For Windows you have to complete the WSL 2 installation by following step 4 of this [guide](https://docs.microsoft.com/en-us/windows/wsl/install-manual#step-4---download-the-linux-kernel-update-package).

For Ubuntu you also have to install docker-compose separately with:
```
sudo apt install docker-compose
```

# Building Docker images
To be able to run the SAMY framework with docker-compose, you first have to build the docker images for each of the SAMY components.
In each repository of the SAMY project are Dockerfiles included. 

To build a docker image with the Dockerfile, change in the directory where the Dockerfile is and run:
```
docker build -t <name of the image> . 
```
(Make sure you do not forget the `.` at the end.)

To be able to use the example docker-compose files, without modifications, use these names:
- SAMYCore: core
- SAMYController: `type of controller`-controller (e.g.: bpmn-controller)
- SAMYPlugins: `name of the plugin`-plugin (e.g.: ur5-plugin)

If you choose other names you have to edit the docker-compose files and change the name of the image for each service.

## Building SAMYCore Docker image
To successful build the SAMYCore Docker image you first have to checkout the docker branch ([What are git branches.](https://www.atlassian.com/de/git/tutorials/using-branches)).

You can do that with the command: `git checkout origin/docker` while you are in the root folder of the SAMYCore repository. 

Then build the docker image with: `docker build -t core .` (Make sure you do not forget the `.` at the end.)

## Building the BPMNbasedController image
To build the BPMNbasedController Docker image you have to first checkout the BPMNbasedController branch.

You can do that with the command: `git checkout origin/BPMNbasedController`

Then build the image with: `docker build -t bpmn-controller .` (Make sure you do not forget the `.` at the end.)

## Writing a Dockerfile for a Python based plugin

To write a Dockerfile for a new plugin you can use this template as a start:
```
# Download base image ubuntu 20.04
FROM ubuntu:20.04

# LABEL about the custom image
LABEL maintainer="mail@mailserver.at"
LABEL version="0.1"
LABEL description="This is custom Docker Image for \
running a Python based SAMYPlugin"

ARG DEBIAN_FRONTEND=noninteractive

## installing dependencies
RUN apt update -y
RUN apt upgrade -y
RUN apt install -y build-essential python3-pip
RUN pip3 install numpy math3d scipy ipython pypubsub python-dateutil pytz lxml cryptography pyyaml

## copy files into image
RUN mkdir /usr/src/samy
WORKDIR /usr/src/samy
COPY . ./
## Install custom opcua package and saymplugin package
RUN pip3 install pip/opcua-0.98.13-py3-none-any.whl 
RUN pip3 install pip/samyplugin-0.2-py3-none-any.whl
```
For this to work there has to be a folder called `pip` with the custom opcua and the samyplugin python packages in the same directory as the Dockerfile. You can find those in the [SAMYPlugin_Templates](https://github.com/TW-Robotics/SAMYPlugins_Templates/tree/main) repository (in the dist folder). If your plugin needs other pip packages, simply add them to the `pip3 install` command.

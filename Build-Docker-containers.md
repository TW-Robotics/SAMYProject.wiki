# Building Docker containers
To be able to run the SAMY framework with docker-compose, you first have to build the docker images for each of the SAMY components.
In each repository of the SAMY project are Dockerfiles included. 

To build a docker image with the Dockerfile change in the directory where the Dockerfile is and run:
```
docker build -t <name of the image> . 
```
(Make sure you do not forget the . at the end.)

To be able to use the example docker-compose files without modifications use these names:
- SAMYCore: core
- SAMYController: `type of controller`-controller (e.g.: bpmn-controller)
- SAMYPlugins: `name of the plugin`-plugin (e.g.: ur5-plugin)
- SAMYConfigEditor: config-editor

If you choose other names you have to edit the docker-compose files and change the names of the services.

## Building SAMYCore Docker container
To successful build the SAMYCore Docker container you first have to checkout the docker branch ([What are git branches.](https://www.atlassian.com/de/git/tutorials/using-branches)).

You can do that with the command: `git checkout origin/docker` while you are in the root folder of the SAMYCore repository. 

Then build the docker container with: `docker build -t core .` (Make sure you do not forget the . at the end.)
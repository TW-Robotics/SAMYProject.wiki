# Building Docker containers
To be able to run the SAMY framework with docker-compose, you first have to build the docker containers for each of the SAMY components.
In each repository of the SAMY project are Dockerfiles included. 

To build a docker container with the Dockerfile change in the directory where the Dockerfile is and run:
```
docker build -t <name of the container> . 
```
To be able to use the example docker-compose files without modifications use these names:
- SAMYCore: core
- SAMYController: `type of controller`Controller (e.g.: BPMNController)
- SAMYPlugins: `name of the plugin`Plugin (e.g.: UR5Plugin)
- SAMYConfigEditor: configEditor

If you choose other names you have to edit the docker-compose files and change the names of the services.
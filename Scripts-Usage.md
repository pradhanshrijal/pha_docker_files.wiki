This page documents all the possible usage of the [`[PHA Docker Files]`](https://github.com/pradhanshrijal/pha_docker_files) which is part of the [`[PHA Project]`](https://pradhanshrijal.github.io/pha-project/).

# Script Flags
The flags used in the scripts are all associated to the following tags:

| Tag | Description |
|:---:|:------------|
| a | `CUSTOM_TAG` is the tag used when building custom-images. |
| b | `COM_FILE` points to the docker-compose file. |
| c | `CONT_NAME` is used to name the container when it is run. |
| d | `UID_VAR` sets the UID of the user to the docker image. |
| e | `ENV_FILE` sets the environment file for docker compose. |
| f | `DOCKERFILE_PATH` sets the Dockerfile for building. |
| g | `GID_VAR` sets the UID of the user to the docker image. |
| i | `DOC_IMG` is the name of the docker image for all tasks. |
| m | `CUSTOM_NAME` is the name used when building custom-images. |
| n | `DOC_IMG_NAME` is used as an alternative to `DOC_FILE` to set the Dockerfile for building. |
| o | `COM_COMMAND` is used set the command for docker-compose. |
| s | `SSI_PATH` sets the path for the folder shared between the host and the container. |
| t | `DOC_TAG` is used to specify the tag for the docker image for all tags. |
| u | `USERNAME` sets the user to be passed to the docker image. | 

# Folder Structure
The sample structure is connected to easily application and highly recommended:
```bash
cd /home/${USER}
mkdir schreibtisch
cd schreibtisch
git clone https://github.com/pradhanshrijal/pha_docker_files --recursive
cd pha_docker_files
```

# Build Docker Images
This section builds images for the [`[PHA Project]`](https://pradhanshrijal.github.io/pha-project/). The examples display all the flags available with the respective scripts, but the flags are all optional parameters.

## Build Command
This is a sample for the simple docker build command.
```bash
docker build -t phaenvs/pha-22:mini-sample -f envs/pha-22-mini/Dockerfile --no-cache .
```

## Docker Build Script
This is a sample for the simple build script with the flag `n` to specify the environments in the `env` folder.
```bash
./build.sh -i phaenvs/pha-22 -n pha-22-mini -t sample
```

## Docker Build Script with Dockerfile
This scripts builds Dockerfiles, and the file path can be specified with the `-f` flag.
```bash
./docker_scripts/build-file.sh -i phaenvs/pha-22 -f envs/pha-22-mini/Dockerfile -t sample
```

## Docker Build Script for User Passing
With this script, any PHA image can be selected to pass the user from the host.
```bash
./docker_scripts/build-user.sh -a custom-${USER} \                 
            -d ${id -u} \
            -f envs/custom-user/Dockerfile \
            -g ${id -g} \
            -i phaenvs/pha-22 \
            -m phaenvs/pha-sample \ 
            -t latest \
            -u ${USER}
```

## Docker Build Script for General User Passing
With this script, any docker image can be selected to pass the user from the host. This is the same file as above but with the default parameters set for general use-case.
```bash
./docker_scripts/build-general-user.sh -a custom-${USER} \                 
            -d ${id -u} \
            -f envs/custom-general-user/Dockerfile \
            -g ${id -g} \
            -i ubuntu \
            -m ubuntu-22 \ 
            -t 22.04 \
            -u ${USER}
```

# Run Docker Containers
This section provides instructions to easily run the container from respective images. Please note that the scripts do not automatically stop or purge docker containers when finished.
## Run Command
This is a sample for run command for a docker container. 
```bash
xhost +local:docker
docker run \ 
    -d \
    --name pha-22-mini \
    -e DISPLAY=$DISPLAY \
    --env=NVIDIA_VISIBLE_DEVICES=all \
    --env=NVIDIA_DRIVER_CAPABILITIES=all  \
    --env=QT_X11_NO_MITSHM=1 \
    --runtime=nvidia \
    --privileged \
    --shm-size=16gb \
    --network host \
    -v /tmp/.X11-unix:/tmp/.X11-unix \
    -v /home/${USER}/schreibtisch/pha_docker_files/docker_share:/home/pha/docker_share \
    -v /media/${USER}:/media/pha \
    -v /dev:/dev \
    --gpus all \
    -it phaenvs/pha-22:mini \
    /bin/bash
```
## PHA Run Script
This script packs the run command into simple instructions.
```bash
./run.sh -c pha-22-mini -i phaenvs/pha-22 \
      -s /home/${USER}/schreibtisch/pha_docker_files/docker_share \
      -t mini 
```

## PHA CPU Run Script
This script packs the run command into simple CPU based instructions.
```bash
./docker_scripts/run-cpu.sh -c pha-22-mini -i phaenvs/pha-22 \
      -s /home/${USER}/schreibtisch/pha_docker_files/docker_share \
      -t mini 
```

## PHA User Run Script
This script runs user specific containers.
```bash
./docker_scripts/run-user.sh -c pha-22-mini -i phaenvs/pha-22 \
      -s /home/${USER}/schreibtisch/pha_docker_files/docker_share \
      -t mini -u ${USER} 
```

## PHA User CPU Run Script
This script runs user specific containers with a CPU basis.
```bash
./docker_scripts/run-user-cpu.sh -c pha-22-mini -i phaenvs/pha-22 \
      -s /home/${USER}/schreibtisch/pha_docker_files/docker_share \
      -t mini -u ${USER} 
```

# Additional Container Commands
In addition to the run commands, here are a few useful commands for the container.

## Execute the Container, Entering
```bash
./docker_scripts/exec-cont.sh -c pha-22-mini
```

## Stop Container
```bash
./docker_scripts/stop-cont.sh -c pha-22-mini
```

## Remove Container
```bash
./docker_scripts/rm-cont.sh -c pha-22-mini
```

# Docker Compose Commands

Docker compose allows for a lot of flexibility. Variables and behaviours can be easily set by chaning the environment file or the compose file.

## Simple Compose
```bash
./docker_scripts/run-compose.sh -b docker_scripts/docker-compose.yaml \ 
            -e docker_scripts/compose-file-mini.env
```

## Compose Commands
It is also possible to change the compose command with the same script. See [`[Compose Introduction]`](https://pradhanshrijal.github.io/blog/a-chaotic-guide-to-using-docker-for-robotics-research-part-iii/#compose-introduction) for all the commands.
```bash
./docker_scripts/run-compose.sh -b docker_scripts/docker-compose.yaml \ 
            -e docker_scripts/compose-file-mini.env -o down
```

## User Compose
With compose it is possible to directly build and run any PHA image with the host user passing in one go.
```bash
./docker_scripts/run-compose.sh -b docker_scripts/docker-compose-user.yaml \ 
            -d $(id -u) -e docker_scripts/compose-file-user.env \
            -g $(id -g)
```

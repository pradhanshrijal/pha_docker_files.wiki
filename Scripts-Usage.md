This page documents all the possible usage of the [`[PHA Docker Files]`](https://github.com/pradhanshrijal/pha_docker_files) which is part of the [`[PHA Project]`](https://pradhanshrijal.github.io/pha-project/).

# Content
- [`[Script Flags]`](#script-flags)
- [`[Build Docker Images]`](#build-docker-images)
  - [`[Build Command]`](#build-command)
  - [`[Docker Build Script]`](#docker-build-script)
  - [`[Docker Build Script with Dockerfile]`](#docker-build-script-with-dockerfile)
  - [`[Docker Build Script for User Passing]`](#docker-build-script-for-user-passing)
  - [`[Docker Build Script for General User Passing]`](#docker-build-script-for-general-user-passing)
- [`[Run Docker Containers]`](#run-docker-containers)
  - [`[PHA Run Script]`](#pha-run-script)
  - [`[PHA CPU Run Script]`](#pha-cpu-run-script) 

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
This section builds images for the [`[PHA Project]`](https://pradhanshrijal.github.io/pha-project/).

## Build Command

```bash
docker build -t phaenvs/pha-22:mini-sample -f envs/pha-22-mini/Dockerfile --no-cache .
```

## Docker Build Script

```bash
./build.sh -i phaenvs/pha-22 -n pha-22-mini -t sample
```

## Docker Build Script with Dockerfile

```bash
./docker_scripts/build-file.sh -i phaenvs/pha-22 -f envs/pha-22-mini/Dockerfile -t sample
```

## Docker Build Script for User Passing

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

## Run Command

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

## PHA CPU Run Script
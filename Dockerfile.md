Below is a docker file with necessary libraries. If you don't want to use docker then you can also use the install commands as reference. 

> Debuggers may not work with this setup a notable example is vscode c/c++ debugger. 
> There are some workarounds to address this but they can be a pain to implement.

### The steps are:

0. Install docker
1. Create docker image form Docker file
2. Use Docker compose to compile the code


# Dockerfile(s)
Create a docker image `libratbag:latest` by running command `docker build -t libratbag:latest .`

> Please feel free to any more docker files for different distros. 

## Ubuntu 

```Dockerfile
# You can change the image to match your system
# https://hub.docker.com/_/ubuntu
FROM ubuntu:groovy

RUN apt-get update && apt-get upgrade -y && apt-get install -y \
    build-essential \ 
    manpages-dev \
    bash \
    less \
    vim \
    software-properties-common \
    libssl-dev \
    libffi-dev \
    libudev-dev\
    libevdev-dev\
    libsystemd-dev \
    libglib2.0-dev\
    libjson-glib-dev\
    check\ 
    valgrind \
    swig \
    libunistring-dev \
    python3 \    
    python3-pip \
    python3-dev \
    python3-setuptools \
    python3-wheel \
    ninja-build

RUN python3 -m pip install meson

```
# Docker Compose 
create a `docker-compose.yml` then run `docker compose up`
```yaml
version: "3.9"
services:
  ratbag:
    build: .
    image: libratbag:latest
    working_dir: /ratbag
    volumes:
      - ./:/ratbag
    command: >
      bash -c "meson builddir --wipe --debug  || 
               meson builddir --debug && 
               ninja -C /ratbag/builddir &&
               chmod -R 777 /ratbag/builddir"
```
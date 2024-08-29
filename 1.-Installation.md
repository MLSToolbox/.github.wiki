## Quick start

To deploy all the services, each one of the repositories already includes script files used for running everything on isolated docker containers. Follow [Docker installation instructions](https://docs.docker.com/engine/install/) depending on your operating system.

### Creating a docker network

The different components are programmed without exposing any way to communicate with them from outside except for the server and the client. For this reason, a [`docker network`](https://docs.docker.com/engine/network/) is used for the backend communication. Use the following command to create the network (the name provided is an example and the one used in the bash scripts. If you intend to use the scripts and a different network name, modify the scripts accordingly).
```sh
docker network create -d none mls-network
```

### Cloning the repositories

All the needed repositories are public and can easily be cloned. Note: the `mls_code_generator` repository depends on another two recursively cloned repositories. 

```sh
git clone https://github.com/MLS-Toobox/mls_toolbox_client
git clone https://github.com/MLS-Toobox/mls_toolbox_server
git clone https://github.com/MLS-Toobox/mls_toolbox_code_assessment
# If Git version >= 2.13
git clone --recurse-submodules https://github.com/MLS-Toobox/mls_code_generator
# If Git version < 2.13
git clone --recursive https://github.com/MLS-Toobox/mls_code_generator
```

### Deploying dockers
Each of the repositories has their own `docker_build.sh`and `docker_run.sh` files. Once both are executed, the system should be up and running!
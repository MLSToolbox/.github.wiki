# The MLS Toolbox Wiki

Welcome to the MLS Toolbox Wiki!

MLS stands for Machine Learning Software, as this set of tools is designed to aid data scientists in the realm of good software engineering practices when working with Machine Learning Pipelines.

## Current capabilities
- Node-based graph editor for ML pipeline code generation
- Code assessment for the quality of currently implemented pipelines

## Components

The MLS Toolbox comprises a set of repositories that split the different components and functionalities of the Toolbox.
- The [MLS Toolbox client](https://github.com/MLS-Toobox/mls_toolbox_client): An Angular-based web application which incorporates a graphic interface to interact with the MLS Toolbox capabilities.
- The [MLS Toolbox server](https://github.com/MLS-Toobox/mls_toolbox_server): An Flask-based application that redirects the client requests to the different services that handle the MLS Toolbox capabilities.
- The [MLS Code generator](https://github.com/MLS-Toobox/mls_code_generator): An Python-based application that generates Python code based on a model description of a pipeline.
- The [MLS Library](https://github.com/MLS-Toobox/mls_lib): A Python library for executing ML pipelines using orchestration.

```mermaid
---
title: MLS Toolbox architecture
---
graph LR;
    mls_toolbox_client[MLS Toolbox Client] --o mls_toolbox_server[MLS Toolbox Server]
    mls_toolbox_server --o mls_code_assess[Code Assessment]
    mls_toolbox_server --o code_gen
    code_gen --o mls_toolbox_server 
    subgraph code_gen [Code generation]
        direction TB
        mls_lib[MLS Library]
        mls_code_gen_config[MLS CG Configuration]
    end
```
## Quick start

To deploy all the services, each one of the repositories already includes script files used for running everything on isolated docker containers. Follow [Docker installation instructions](https://docs.docker.com/engine/install/) depending on your operating system.

### Creating a docker network

The different components are programmed without exposing any way to communicate with them from outside except for the server and the client. For this reason, a [`docker network`](https://docs.docker.com/engine/network/) is used for the backend communication. Use the following command to create the network (the name provided is an example and the one used in the bash scripts. If you intend to use the scripts and a different network name, modify the scripts accordingly).
```shell
docker network create -d none mls-network
```

### Cloning the repositories

All the needed repositories are public and can easily be cloned. Note: the `mls_code_generator` repository depends on another two repositories that are cloned recursively. 

```shell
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
![mls toolbox logo](https://raw.githubusercontent.com/MLS-Toobox/mls_toolbox/main/media/horizontal.png)


# The MLS Toolbox Wiki!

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
# Quickstart
Follow the [installation](https://github.com/MLS-Toobox/mls_toolbox/wiki/1.-Installation) instructions in our wiki for start using the MLS Toolbox!

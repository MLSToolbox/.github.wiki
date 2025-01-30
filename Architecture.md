The MLS Toolbox comprises a set of repositories that split the different components and functionalities of the Toolbox.
- The [MLS Toolbox client](https://github.com/MLS-Toobox/mls_toolbox_client): An Angular-based web application which incorporates a graphic interface to interact with the MLS Toolbox capabilities.
- The [MLS Toolbox server](https://github.com/MLS-Toobox/mls_toolbox_server): An Flask-based application that redirects the client requests to the different services that handle the MLS Toolbox capabilities.
- The [MLS Code generator](https://github.com/MLS-Toobox/mls_code_generator): An Python-based application that generates Python code based on a model description of a pipeline.
- The [MLS Library](https://github.com/MLS-Toobox/mls_lib): A Python library for executing ML pipelines using orchestration.

| Repository | Name | Description |
| ---| ---- | ----------- |
| [mls_toolbox_client](https://github.com/MLS-Toobox/mls_toolbox_client) | MLSToolbox editor client | An Angular-based user interface component for displaying the graphical editor |
| [mls_toolbox_server](https://github.com/MLS-Toobox/mls_toolbox_server) | MLSToolbox editor server | A Flask-based component for redirecting the mls_toolbox_client requests to the functionalities provided by the mls_code_generator |
| [mls_code_generator](https://github.com/MLS-Toobox/mls_code_generator) | MLS Pipeline code generator | A Python component for mainly generating Python code for the ML pipelines represented in the editor |
| [mls_lib](https://github.com/MLS-Toobox/mls_lib) | MLS Library | A Python library containing object classes, used in the generated code, representing the structure and the main concepts required to instantiate any pipeline, its stages and the tasks that these stages perform |
| [mls_code_assessment](https://github.com/MLS-Toobox/mls_code_assessment) | MLSToolbox editor server | A Python component for assessing the quality of Python ML pipelines manually implemented |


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
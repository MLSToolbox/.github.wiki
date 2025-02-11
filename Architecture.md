MLSToolbox is a web application with a modular, loosely coupled and extensible architecture to provide flexibility and ease of integration of new tools. Currently, MLSToolbox provide two tools: MLSToolbox Code Generator and MLSToolbox Code Assessment.


<p align="center" width="100%">
   <img src="https://raw.githubusercontent.com/MLS-Toobox/mls_toolbox/main/media/MLSToolbox_architecture.png" alt="MLS Toolbox architecture" width="50%">
</p>

# Components
| Component| Description |
| ---| ----------- |
| [mls_toolbox_client](https://github.com/MLS-Toobox/mls_toolbox_client) | An Angular-based component for displaying the graphical interface and for requesting the services provided by the MLSToolbox tools|
| [mls_toolbox_server](https://github.com/MLS-Toobox/mls_toolbox_server) | A Flask-based component for redirecting the mls_toolbox_client requests to the services provided by the MLSToolbox tools |
| [mls_code_generator](https://github.com/MLS-Toobox/mls_code_generator) | A Python component for mainly generating Python code for the ML pipelines represented in the editor |
| [mls_lib](https://github.com/MLS-Toobox/mls_lib) | A Python library containing object classes, used in the generated code, representing the structure and the main concepts required to instantiate any pipeline, its stages and the tasks that these stages perform |
| [mls_code_assessment](https://github.com/MLS-Toobox/mls_code_assessment) | A Python component for assessing the quality of Python ML pipelines manually implemented |

The MLSToolbox decouples the frontend (mls_toolbox_client) and the different tools provided by the backend using an intermediate server (mls_toolbox_server). The mls_toolbox_server redirects requests from the client to the desired tool. 

Each new tool to be added has to be wrapped around a web server, and its services need to be exposed on the endpoints of the server. The frontend can be expanded by creating new Angular components and services and modifying the mls_toolbox_client to provide the user interface of the new tool added. 

Details about extending the tools currently provided by MLSToolbox are available in their own documentation.
# Adding new tools
The system decouples the backend and tools implementation using an intermediate server. The MLS Server redirects requests from the client to the desired tool. 

With this design, each new functionality has to be wrapped around a web server, and its functionalities need to be exposed on the endpoints of the server.

After connecting everything, the front end can be expanded by creating new Angular components and services and modifying the MLS Toolbox Client. As the backend is independent from the front end, entire new implementations of the client can be done.

The details about extending each tool is available in the corresponding documentation.
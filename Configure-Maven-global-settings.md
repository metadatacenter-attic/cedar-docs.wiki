###Introduction
The project has some dependencies on the environment that is installed onto.

Currently this mainly means that we are using:
* different REST API base paths
* different BioPortal API keys
* different Swagger URLs for REST API documentation

for the different environments.
Some of these are handled on the client code by _gulp_, some are handled in the server code.
In order to have this automated, Maven profiles are used.

The Maven profile that is used as a default is stored in the _CEDAR_MAVEN_PROFILE_ environment variable, and it should be already set based on this guide.
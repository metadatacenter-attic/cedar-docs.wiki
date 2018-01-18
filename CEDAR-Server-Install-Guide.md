```These instructions are deprecated and are kept for reference only. We have adopted a [Docker-based installation process](https://github.com/metadatacenter/cedar-docker-deploy) that supersede these instructions.```

### Introduction

The application is composed from several micro services. All services need to be installed, configured, and run separately.

The process is similar for all Unix-based operating systems, with small differences. In this guide we will present the steps for Mac OS X and for Red Hat Enterprise Linux 6.6. In case of other Unix-based systems, the steps should be similar.

We present how to set up a development environment on OS X, and a production environment on Red Hat.

### Versions
For the versions of the different components, see the [CEDAR parent POM](https://github.com/metadatacenter/cedar-parent/blob/develop/pom.xml).

### Special remarks for Red Hat
* The commands are executed with a dedicated user, _cedar_, who has sudo privileges.
* **Nothing should be installed with root unless explicitly specified!**

#### Important note for RHEL #1
If you log in to the server with your own account, and want to switch to the _cedar_ service account, but you do not know its password, use the following line to switch user:

    sudo su - cedar

#### Important note for RHEL #2
If you see commands in this guide that should be executed using _sudo_, but you do not know the password of _cedar_ user, you should log out from the _cedar_ session and log in using your own user, execute the _sudo_-prefixed command there, and switch back to the _cedar_ user. Be careful, because working directories change when switching users.

### General note for all systems
If things are not happening as they should, please always check if all the configuration changes are applied to the services. Please stop and start the servers that you suspect are behaving strangely. The two likely culprits are:

* Nginx
* Keycloak

### The steps


1. Create a service user
   1. [[Introduction|Create a service user]]
   1. [[Service user on OS X|Service user on OS X]]
   1. [[Create a service user on RHEL 6.6|Create a service user on RHEL 6.6]]
1. Create a home directory for the project
   1. [[Introduction|Create home directory for the project]]
   1. [[Create home directory for the project on OS X|Create home directory for the project on OS X]]
   1. [[Create home directory for the project on RHEL 6.6|Create home directory for the project on RHEL 6.6]]
1. Configure environment variables and aliases
   1. [[Introduction|Configure environment variables]]
   1. [[Configure environment variables on OS X|Configure environment variables on OS X]]
   1. [[Configure environment variables on RHEL 6.6|Configure environment variables on RHEL 6.6]]
   1. [[Environment variable values|Environment variable values]]
1. Create a log directory for the project
   1. [[Create log directory|Create log directory]]
1. Get the code
   1. [[List of Repositories|List of Repositories]]
   1. [[Clone the projects from Github on OS X|Clone the projects from Github on OS X]] 
   1. [[Download the components via Subversion Export on RHEL 6.6|Download the components via Subversion Export on RHEL 6.6]]
   1. [[Download the components on RHEL 6.6 via Git Clone|Download the components on RHEL 6.6 via Git Clone]]
1. Install JDK
   1. [[Install JDK on OS X|Install JDK on OS X]]
   1. [[Install JDK on RHEL 6.6|Install JDK on RHEL 6.6]]
1. Install Homebrew
   1. [[Install Homebrew on OS X|Install Homebrew on OS X]]
1. Install Maven
   1. [[Install Maven on OS X|Install Maven on OS X]]
   1. [[Install Maven on RHEL 6.6|Install Maven on RHEL 6.6]]
1. Install MongoDB
   1. [[Install MongoDB on OS X|Install MongoDB on OS X]]
   1. [[Install MongoDB on RHEL 6.6|Install MongoDB on RHEL 6.6]]
1. Install Elasticsearch
   1. [[Install and Configure Elasticsearch on OS X|Install and Configure Elasticsearch on OS X]]
   1. [[Install and Configure Elasticsearch on RHEL 6.6|Install and Configure Elasticsearch on RHEL 6.6]]
1. Install Nginx
   1. [[Introduction|Install Nginx]]
   1. [[Install Nginx on OS X|Install Nginx on OS X]]
   1. [[Install Nginx on RHEL 6.6|Install Nginx on RHEL 6.6]]
1. Install Redis
   1. [[Introduction|Install Redis]]
   1. [[Install Redis on OS X|Install Redis on OS X]]
   1. [[Install Redis on RHEL 6.6|Install Redis on RHEL 6.6]]
1. Configure host names
   1. [[Configure host names|Configure host names]]
   1. [[Configure host names on OS X|Configure host names on OS X]]
   1. [[Configure host names on RHEL 6.6|Configure host names on RHEL 6.6]]
1. Configure Nginx for Keycloak
   1. [[Introduction|Configure Nginx for Keycloak]]
   1. [[Configure Nginx for Keycloak on OS X|Configure Nginx for Keycloak on OS X]]
   1. [[Configure NginX for Keycloak on RHEL 6.6|Configure NginX for Keycloak on RHEL 6.6]]
1. Install Keycloak
   1. [[Introduction|Install Keycloak]]
   1. [[Install Keycloak on OS X|Install Keycloak on OS X]] 
   1. [[Install Keycloak on RHEL 6.6|Install Keycloak on RHEL 6.6]]
   1. [[Verify the installation|Verify Keycloak installation]]
1. Configure Keycloak
   1. [[Start Keycloak in standalone mode|Start Keycloak in standalone mode]]
   1. [[Configure Keycloak on OS X|Configure Keycloak on OS X]]
   1. [[Configure Keycloak on RHEL 6.6|Configure Keycloak on RHEL 6.6]]
   1. [[Import CEDAR Theme and Realm on OS X|Import CEDAR Theme and Realm on OS X]]
   1. [[Import CEDAR Theme and Realm on RHEL 6.6|Import CEDAR Theme and Realm on RHEL 6.6]]
   1. [[Create admin user for CEDAR realm|Create admin user for CEDAR realm]]
1. Install Neo4j
   1. [[Introduction|Install Neo4j]]
   1. [[Install Neo4j on OS X|Install Neo4j on OS X]] 
   1. [[Install Neo4j on RHEL 6.6|Install Neo4j on RHEL 6.6]]
   1. [[Update environment variables with Neo4j values|Update environment variables with Neo4j values]]
1. Configure HTTPS for Nginx to Keycloak Communication
   1. [[Introduction|Configure HTTPS for Keycloak]]
   1. [[Generate the certificate with keytool on RHEL 6.6|Generate the certificate with keytool on RHEL 6.6]]
   1. [[Configure HTTPS for Keycloak on OS X|Configure HTTPS for Keycloak on OS X]]
   1. [[Configure HTTPS for Keycloak on RHEL 6.6|Configure HTTPS for Keycloak on RHEL 6.6]]
1. Generate keycloak.json 
   1. [[Generate keycloak.json|Configure Keycloak for Host and Export keycloak.json]]
1. Install NodeJS, NPM, Gulp
   1. [[Setup NodeJS, NPM, Gulp on OS X|Setup NodeJS, NPM, Gulp on OS X]]
   1. [[Setup NodeJS, NPM, Gulp on RHEL 6.6|Setup NodeJS, NPM, Gulp on RHEL 6.6]]
1. Launch the third-party back end components
   1. [[Launch the third-party back end components|Launch the third-party back end components]]
1. Build an launch the back end
   1. [[Build the code|Build the code]]
   1. [[Add Keycloak event listener|Add Keycloak event listener]]
   1. [[Initialize the back end|Initialize the back end]]
   1. [[Launch the servers|Launch the servers]]
1. Configure Nginx for HTTPS using a Signed Certificate
   1. [[Introduction|Configure NginX]]
   1. [[Installing Let's Encrypt on RHEL 6.6|Installing Let's Encrypt on RHEL 6.6]]
   1. [[Configure Nginx on OS X|Configure NginX on OS X]]
   1. [[Configure Nginx on RHEL 6.6 with Let's Encrypt|Configure NginX on RHEL 6.6 with Let's Encrypt]]
1. Build and launch the front end
   1. [[Configure and launch the front end|Configure and launch the front end]]
   1. [[Testing the front end|Testing the front end]]
1. Launch every component
   1. [[Launch every component|Launch every component]]
   1. [[Stop every component|Stop every component]]
1. Useful scripts
   1. [[Useful scripts|Useful scripts]]
1. iTerm2 + zsh + oh-my-zsh on OS X
   1. [[iTerm2 + zsh + oh-my-zsh on OS X|iTerm2 + zsh + oh-my-zsh on OS X]]
1. Using a Self-Signed Certificate when Configuring Nginx for SSL
   1. [[Introduction|Generate Self-Signed Certificate]] 
   1. Generate self-signed certificate for Nginx
      1. [[Introduction|Generate certificate for NginX]]
      1. [[Generate certificate for NginX on OS X|Generate certificate for NginX on OS X]]
      1. [[Generate certificate for NginX on RHEL 6.6|Generate certificate for NginX on RHEL 6.6]]
   1. Configure NginX with self-signed certificate
      1. [[Introduction|Configure NginX]]
      1. [[Configure NginX on RHEL 6.6|Configure NginX on RHEL 6.6]]
   1. Import ca.crt as a trusted certificate
      1. [[Import ca.crt as a trusted certificate|Import ca.crt as a trusted certificate]]
      1. [[Import ca.crt as a trusted certificate on OS X|Import ca.crt as a trusted certificate on OS X]]
      1. [[Import ca.crt as a trusted certificate on RHEL 6.6|Import ca.crt as a trusted certificate on RHEL 6.6]]
   1. Install Root CA certificate
      1. [[Install Root CA certificate|Install Root CA certificate]]

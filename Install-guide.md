###Introduction

The application is composed from several small services. All services need to be installed, configured, and run separately.

The process is similar for all Unix-based operating systems, with small differences. In this guide we will present the steps for Mac OS X and for Red Hat Enterprise Linux 6.6. In case of other Unix-based systems, the steps should be similar.

We present how to set up a development environment on OS X, and a production environment on Red Hat.

###Versions
For the versions of the different components, please check out the below page:

[[Software component versions]]

###Special remarks for Red Hat
* the commands are executed with a dedicated user, _cedar_, who has sudo privileges.
* **nothing should be installed with root unless explicitly specified so!**
* the application will be accessed using the following domain: _cedar.metadatacenter.net_
* the IP of the ```cedar-dev2.stanford.edu``` server is _71.67.213.120_

####Important note for RHEL #1
If you log in to the server with your own account, and want to switch to the _cedar_ service account, but you do not know its password, use the following line to switch user:

    sudo su - cedar

####Important note for RHEL #2
If you see commands in this guide that should be executed using _sudo_, but you do not know the password of _cedar_ user, you should log out from the _cedar_ session and log in using your own user, execute the _sudo_-prefixed command there, and switch back to the _cedar_ user. Be careful, because working directories change when switching users.

###General note for all systems
If things are not happening as they should, please always check if all the configuration changes are applied to the services. Please stop and start the servers that you suspect are behaving strangely. The two likely culprits are:
* nginx
* keycloak

###The steps

1. Create a home directory for the project
  1. [[Introduction|Create home directory for the project]]
  1. [[Create home directory for the project on OS X|Create home directory for the project on OS X]]
  1. [[Create home directory for the project on RHEL 6.6|Create home directory for the project on RHEL 6.6]]
1. Configure environment variables and aliases
  1. [[Configure environment variables on OS X|Configure environment variables on OS X]]
  1. [[Configure environment variables on RHEL 6.6|Configure environment variables on RHEL 6.6]]
1. Get the code
  1. [[List of Repositories|List of Repositories]]
  1. [[Clone the projects from Github on OS X|Clone the projects from Github on OS X]]
  1. [[Download the components via Subversion Export on RHEL 6.6|Download the components via Subversion Export on RHEL 6.6]]
  1. [[Download the components on RHEL 6.6 via Git Clone|Download the components on RHEL 6.6 via Git Clone]]
1. Configure aliases
  1.  [[Configure aliases|Configure aliases]]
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
1. Install Nginx
  1. [[Introduction|Install Nginx]]
  1. [[Install Nginx on OS X|Install Nginx on OS X]]
  1. [[Install Nginx on RHEL 6.6|Install Nginx on RHEL 6.6]]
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
1. Configure HTTPS for Keycloak
  1. [[Introduction|Configure HTTPS for Keycloak]]
  1. [[Generate the certificate with keytool on RHEL 6.6|Generate the certificate with keytool on RHEL 6.6]]
  1. [[Configure HTTPS for Keycloak on OS X|Configure HTTPS for Keycloak on OS X]]
  1. [[Configure HTTPS for Keycloak on RHEL 6.6|Configure HTTPS for Keycloak on RHEL 6.6]]
1. Generate certificate for Nginx
  1. [[Introduction|Generate certificate for NginX]]
  1. [[Generate certificate for NginX on OS X|Generate certificate for NginX on OS X]]
  1. [[Generate certificate for NginX on RHEL 6.6|Generate certificate for NginX on RHEL 6.6]]
1. Configure NginX
  1. [[Introduction|Configure NginX]]
  1. [[Configure NginX on OS X|Configure NginX on OS X]]
  1. [[Configure NginX on RHEL 6.6|Configure NginX on RHEL 6.6]]
1. Import ca.crt as a trusted certificate
  1. [[Import ca.crt as a trusted certificate|Import ca.crt as a trusted certificate]]
  1. [[Import ca.crt as a trusted certificate on OS X|Import ca.crt as a trusted certificate on OS X]]
  1. [[Import ca.crt as a trusted certificate on RHEL 6.6|Import ca.crt as a trusted certificate on RHEL 6.6]]
1. Install Root CA certificate
  1. [[Install Root CA certificate|Install Root CA certificate]]
1. Export keycloak.json
  1. [[Export keycloak.json|Export keycloak.json]]
1. Install NodeJS, NPM, Gulp
  1. [[Setup NodeJS, NPM, Gulp on OS X|Setup NodeJS, NPM, Gulp on OS X]]
  1. [[Setup NodeJS, NPM, Gulp on RHEL 6.6|Setup NodeJS, NPM, Gulp on RHEL 6.6]]
1. Launch the third-party back end components
  1. [[Launch the third-party back end components on OS X|Launch the third-party back end components on OS X]]
1. Configure Maven global settings
  1. [[Configure Maven global settings|Configure Maven global settings]]
1. Build an launch the back end
  1. [[Build and launch the servers on OS X|Build and launch the servers on OS X]]
  1. [[Configure and launch the back end on RHEL 6.6|Configure and launch the back end on RHEL 6.6]]
1. Build and launch the front end
  1. [[Configure and launch the front end on OS X|Configure and launch the front end on OS X]]
  1. [[Configure and launch the front end on RHEL 6.6|Configure and launch the front end on RHEL 6.6]]
1. Launch every component
  1. [[Launch every component on OS X|Launch every component on OS X]]
  1. [[Stop every component on OS X|Stop every component on OS X]]
1. Useful scripts
  1. [[Useful scripts|Useful scripts]]
1. iTerm2 + zsh + oh-my-zsh on OS X
  1. [[iTerm2 + zsh + oh-my-zsh on OS X|iTerm2 + zsh + oh-my-zsh on OS X]]


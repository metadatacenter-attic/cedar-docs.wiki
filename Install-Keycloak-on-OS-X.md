###Download the latest stable version
The steps are:
* Download the last stable release (1.9.0 at the time of writing) from Keycloak download page: http://keycloak.jboss.org/downloads
* Extract the archive
* Rename the directory to _keycloak_
* Remove the archive file if you are sure you no longer need it

The copy the directory to the CEDAR base installation directory, e.g.,

    mv keycloak $CEDAR_HOME

At the end you should be able to perform the following command

    gokk
    pwd

It should say something like:

    ~/Development/git_repos/CEDAR/keycloak
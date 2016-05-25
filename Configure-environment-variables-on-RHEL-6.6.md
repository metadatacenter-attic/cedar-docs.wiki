###Configure environment variables
This is not a mandatory step but we use these variables throughout this guide, so it is recommended to do so. Edit

    ~/.bash_profile

Add the following lines:

    #CEDAR home
    export CEDAR_HOME=/srv/cedar/
    #Keycloak home
    export KEYCLOAK_HOME=$CEDAR_HOME/keycloak/
    #NginX home
    export NGINX_HOME=/etc/nginx/

    #CEDAR Maven/gulp profile
    export CEDAR_PROFILE=production
    #CEDAR hostname
    export CEDAR_HOST=metadatacenter.net
    #CEDAR BioPortal API Key
    export CEDAR_BIOPORTAL_API_KEY="<CEDAR_BIOPORTAL_API_KEY>"
    #CEDAR Google Analytics Key
    export CEDAR_ANALYTICS_KEY="<CEDAR_ANALYTICS_KEY>"
    #CEDAR Neo4J Transaction REST API URL
    export CEDAR_NEO4J_TRANSACTION_URL="<CEDAR_NEO4J_TRANSACTION_URL>"
    #CEDAR Auth String for Neo4J
    export CEDAR_NEO4J_AUTH_STRING="<CEDAR_NEO4J_AUTH_STRING>"
    #CEDAR Admin user UUID
    export CEDAR_ADMIN_USER_UUID="<CEDAR_ADMIN_USER_UUID>"
    #CEDAR Admin user Password
    export CEDAR_ADMIN_USER_PASSWORD="<CEDAR_ADMIN_USER_PASSWORD>"

    #Include CEDAR aliases
    source $CEDAR_HOME/cedar-util/bin/profile_include.sh

The CEDAR base directory can be any of your choice, but make sure you create the given directory and that you have full access to.

For the explanation of the values that need to be replaced, please see the OS X version of this page.

If you want to have this variable in the current session, load the file:

    source ~/.bash_profile

To make sure that the aliases work try executing:

    gocedar

This should take you to the CEDAR root directory. You can verify this by executing:

    pwd

###Configure environment variables

This is not a mandatory step but we use these variables throughout this guide, so it is recommended to do so. Edit

    ~/.bash_profile

Add the following lines:

    #CEDAR home
    export CEDAR_HOME=~/Development/git_repos/CEDAR/
    #Keycloak home
    export KEYCLOAK_HOME=$CEDAR_HOME/keycloak/
    #NginX home
    export NGINX_HOME=/usr/local/etc/nginx/

    #CEDAR Maven/gulp profile
    export CEDAR_PROFILE=development
    #CEDAR hostname
    export CEDAR_HOST=metadatacenter.orgx
    #CEDAR BioPortal API Key
    export CEDAR_BIOPORTAL_API_KEY="!!! your API Key here !!!"
    #CEDAR Google Analytics Key
    export CEDAR_ANALYTICS_KEY="!!! your Google Analytics Key here !!!"
    #CEDAR Neo4J Transaction REST API URL
    export CEDAR_NEO4J_TRANSACTION_URL="!!! your neo4j Transaction API REST URL here !!!"
    #CEDAR Auth String for Neo4J
    export CEDAR_NEO4J_AUTH_STRING="!!! your neo4j Transaction API REST Authorization string here !!!"
    #CEDAR Admin user UUID
    export CEDAR_ADMIN_USER_UUID="!!! your CEDAR realm Admin user's ID from Keycloak !!!"

    #Include CEDAR aliases
    source $CEDAR_HOME/cedar-util/bin/profile_include.sh

The CEDAR base directory can be any of your choice, but make sure you create the given directory and that you have full access to.

If you want to have this variable in the current session, load the file:

    source ~/.bash_profile


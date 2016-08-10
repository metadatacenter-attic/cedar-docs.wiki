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

The CEDAR base directory can be any of your choice, but make sure you create the given directory and that you have full access to.

Replace the ```<ABC>``` values based on the below explanation:

**CEDAR_BIOPORTAL_API_KEY** - BioPortal API key for CEDAR system

**CEDAR_ANALYTICS_KEY** - if you want to disable the inclusion of the tracking code, set this value to the *false* literal

**CEDAR_NEO4J_TRANSACTION_URL** - this probably has the following form: http://localhost:7474/db/data/transaction/commit . For explanation on how to get the data, please read below.

**CEDAR_NEO4J_AUTH_STRING** - this value can be easily found on the neo4j browser interface. It has the following form: *"Basic bbaassee6644"* where *bbaassee6644* is the base64 encoded version of the *username:password* string . For explanation on how to get the data, please read below.

**CEDAR_ADMIN_USER_UUID** - it is the Keycloak internal id (UUID) of the CEDAR realm admin user. This is not the same as the global Keycloak admin user. You should create this user after you set up the CEDAR Keycloak realm. Please leave the placeholder in the script file, you will replace that after Keycloak is set up.

**CEDAR_ADMIN_USER_PASSWORD** - it is the plain text password of the CEDAR realm admin user. This is not the same as the global Keycloak admin user. You should create this user after you set up the CEDAR Keycloak realm. Please leave the placeholder in the script file, you will replace that after Keycloak is set up.

###Getting the neo4j related data###

Follow the above steps:

* Open neo4j browser application. It should run on: http://localhost:7474/browser/
* On the top of the page you will see a command prompt, with a blinking cursor. Type ```a``` there, and press the "Play" sign on the right of that row
* An error will be presented, click on the ```<code>``` vertical tab on the left
* Under ```Request``` you will see the ```Authorization``` string. Use this one in your environment
* Under ```Response``` you will see the ```Location``` string. Use this as the transaction API URL, but replace the last number (the transaction id) with the string ```commit```

If you want to have this variable in the current session, load the file:

    source ~/.bash_profile
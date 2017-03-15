###Configure environment variables

Edit

    ~/.bash_profile

Add the following lines:

    #CEDAR home
    export CEDAR_HOME=~/Development/git_repos/CEDAR/
    #Keycloak home
    export KEYCLOAK_HOME=$CEDAR_HOME/keycloak/
    #NginX home
    export NGINX_HOME=/usr/local/etc/nginx/

    #CEDAR Maven/gulp profile
    export CEDAR_PROFILE=local
    #CEDAR hostname
    export CEDAR_HOST=metadatacenter.orgx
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
    #CEDAR Admin user API Key
    export CEDAR_ADMIN_USER_API_KEY="<CEDAR_ADMIN_USER_API_KEY>"
    #CEDAR Resource Server User Event Callback
    export CEDAR_RESOURCE_SERVER_USER_CALLBACK_URL="<CEDAR_RESOURCE_SERVER_USER_CALLBACK_URL>"
    #CEDAR Resource Server Admin Operation Callback
    export CEDAR_RESOURCE_SERVER_ADMIN_CALLBACK_URL="<CEDAR_RESOURCE_SERVER_ADMIN_CALLBACK_URL>"
    #CEDAR Keycloak Client ID
    export CEDAR_KEYCLOAK_CLIENT_ID="cedar-angular-app"
    #CEDAR Protractor test user names and passwords
    export CEDAR_TEST_USER1="<CEDAR_TEST_USER1>"
    export CEDAR_TEST_USER1_PASSWORD="<CEDAR_TEST_USER1_PASSWORD>"
    export CEDAR_TEST_USER1_NAME="Test User 1"
    export CEDAR_TEST_USER1_UUID="<CEDAR_TEST_USER1_UUID>"
    export CEDAR_TEST_USER2="<CEDAR_TEST_USER2>"
    export CEDAR_TEST_USER2_PASSWORD="<CEDAR_TEST_USER2_PASSWORD>"
    export CEDAR_TEST_USER2_NAME="Test User 2"
    export CEDAR_TEST_USER2_UUID="<CEDAR_TEST_USER2_UUID>"
    export CEDAR_TEST_USER3="<CEDAR_TEST_USER3>"
    export CEDAR_TEST_USER3_PASSWORD="<CEDAR_TEST_USER3_PASSWORD>"
    export CEDAR_TEST_USER3_NAME="Test User 3"
    export CEDAR_TEST_USER3_UUID="<CEDAR_TEST_USER3_UUID>"
    #CEDAR Selenium server jar
    export CEDAR_SELENIUM_SERVER_JAR="2.53.1-server.jar"
    #CEDAR Chrome driver
    export CEDAR_CHROME_DRIVER="2.25-x64-chromedriver"
    # FTP password for NCBI FTP server; in CEDAR password stash
    CEDAR_NCBI_SRA_FTP_PASSWORD="<CEDAR_NCBI_SRA_FTP_PASSWORD>"
    #Include CEDAR aliases
    source $CEDAR_HOME/cedar-util/bin/profile_include.sh

After completion you can get these variables in the current session as follows:

    source ~/.bash_profile

The CEDAR base directory can be any of your choice. The directory ```/srv/cedar/``` is the current default and should be used unless you have a good reason not to.

The other variables can be set as follows:

**CEDAR_BIOPORTAL_API_KEY** - BioPortal API key for CEDAR system

**CEDAR_ANALYTICS_KEY** - if you want to disable the inclusion of the tracking code, set this value to the *false* literal


**CEDAR_ADMIN_USER_UUID** - it is the Keycloak internal id (UUID) of the CEDAR realm admin user. This is not the same as the global Keycloak admin user. You should create this user after you set up the CEDAR Keycloak realm. Please leave the placeholder in the script file, you will replace that after Keycloak is set up.

**CEDAR_ADMIN_USER_PASSWORD** - it is the plain text password of the CEDAR realm admin user. This is not the same as the global Keycloak admin user. You should create this user after you set up the CEDAR Keycloak realm. Please leave the placeholder in the script file, you will replace that after Keycloak is set up.

**CEDAR_NEO4J_TRANSACTION_URL** - this probably has the following form: ```http://localhost:7474/db/data/transaction/commit ```. Please leave the placeholder in the script file, you will replace that after Neo4j is set up.

**CEDAR_NEO4J_AUTH_STRING** - this value can be found on the neo4j browser interface. It has the following form: *"Basic bbaassee6644"* where *bbaassee6644* is the base64 encoded version of the *username:password* string. Please leave the placeholder in the script file, you will replace that after Neo4j is set up.

**CEDAR_ADMIN_USER_API_KEY** - the value is the API KEY in UUID form for the ```cedar-admin``` user. This can be found in the MongoDB, or on the CEDAR application user profile page after logging in with ```cedar-admin```.

**CEDAR_RESOURCE_SERVER_USER_CALLBACK_URL** - the value of the resource server keycloak event listener endpoint on user events. This will be ```https://resource.metadatacenter.orgx/command/auth-user-callback``` on a developer machine.

**CEDAR_RESOURCE_SERVER_ADMIN_CALLBACK_URL** - the value of the resource server keycloak event listener endpoint on admin events. This will be ```https://resource.metadatacenter.orgx/command/auth-admin-callback``` on a developer machine.

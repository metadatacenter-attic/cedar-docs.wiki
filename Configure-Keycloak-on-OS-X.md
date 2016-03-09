

Since we set up nginx to proxy that port to _auth.metadatacenter.orgx:80_, we can access it from the browser:

http://auth.metadatacenter.orgx/

###Set up admin user

The above link will redirect to the initial admin user creation page

http://auth.metadatacenter.orgx/auth/

Please fill in the form with an admin user name and a strong password, keep these in a safe place (KeepassX for instance)

###Log in to the admin console
After this, log in to the "Administration console" using the link on the page, or this one:

http://auth.metadatacenter.orgx/auth/admin/

You will see one existing Realm, named "Master". Familiarize yourself with the admin console, if you'd like.

###Stop Keycloak

You can do this by pressing Ctrl-C in its console.

###Import CEDAR Theme

Copy CEDAR theme:
    
    goconf
    cp -a keycloak/standalone/configuration/themes/* $KEYCLOAK_HOME/standalone/configuration/themes/

###Import CEDAR Realm

Go to the directory where the config data is located:

    goconf
    cd keycloak/realms

Import the Keycloak realm:

    $KEYCLOAK_HOME/bin/standalone.sh -Dkeycloak.migration.action=import \
    -Dkeycloak.migration.provider=singleFile \
    -Dkeycloak.migration.file=keycloak-realm.CEDAR.metadatacenter.orgx.json \
    -Dkeycloak.migration.strategy=OVERWRITE_EXISTING

Stop the Keycloak server (by pressing Ctrl-C in its console).

Start the Keycloak server in standalone mode:

    $KEYCLOAK_HOME/bin/standalone.sh

or

    gokk
    ./bin/standalone.sh
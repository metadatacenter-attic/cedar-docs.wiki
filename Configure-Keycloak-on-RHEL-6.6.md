###Start Keycloak in standalone mode

    gokk
    ./bin/standalone.sh

###Access Keycloak using the browser

In the output, look for a line like the following:

    INFO  [org.wildfly.extension.undertow] (MSC service thread 1-2) WFLYUT0006: Undertow HTTP listener default listening on 127.0.0.1:8080

This will tell you that Keycloak is listening on port 8080.
Since we set up nginx to proxy that port to _auth.metadatacenter.net:80_, we can access it from the browser:

http://auth.metadatacenter.net/

###Set up admin user

The above link will redirect to the initial admin user creation page

http://auth.metadatacenter.net/auth/

Please fill in the form with an admin user name and a strong password, keep these in a safe place (KeepassX for instance)

###Log in to the admin console
After this, log in to the "Administration console" using the link on the page, or this one:

http://auth.metadatacenter.net/auth/admin/

You will see one existing Realm, named "Master". Familiarize yourself with the admin console, if you prefer.

###Stop the application
You can do this by pressing Ctrl+C
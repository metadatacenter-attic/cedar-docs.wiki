###Access Keycloak admin console

Keycloak has a configuration information that needs to be accessible by any service that communicates with Keycloak. We download this information and put it in a file called ```keycloak.json``` in the base CEDAR directory.

Access the Keycloak adminintration console on the ```auth``` sub-domain, e.g.,

    https://auth.metadatacenter.net
    https://auth.staging.metadatacenter.net

and log in as ```administrator```.

###Export keycloak.json

* In the left menu, on the top, choose CEDAR realm, if it is not already active.
* Click _Clients_ in the left menu
* Click _cedar-angular-app_ from the list
* Click _Installation_ tab
* Select _Keycloak OIDC keycloak.json_ from the dropdown

Copy the content of the text area, paste it into a file named _keycloak.json_ in _$CEDAR_HOME_:

    vi $CEDAR_HOME/keycloak.json
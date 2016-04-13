###Access Keycloak admin console

Keycloak has a configuration information that needs to be accessible by any service that communicates with Keycloak. We download this information and put it in a file called ```keycloak.json``` in the base CEDAR directory.

Access the Keycloak adminintration console on the ```auth``` sub-domain, e.g.,

    https://auth.metadatacenter.net
    https://auth.staging.metadatacenter.net

and log in as ```administrator```.

###Perform Host-specific Configuration

First, select the ```CEDAR``` realm and go to ```Realm Settings``` (via menu on left).

Select the ```Keys``` tab. Click on ```Generate new keys```.

Then go to the ```Tokens``` tab and set ```SSO Session Idle``` to 24 hours.

Select the ```Clients``` option on the left menu and click on ```cedar-angular-app```.


Set ```Valid Redirect URIs``` to the ```cedar.<HOSTNAME>/*``` for HTTP and HTTPS, e.g.,

    http://cedar.staging.metadatacenter.net/*
    https://cedar.staging.metadatacenter.net/*.

Similarly, set ```Web Origins``` to ```cedar.<HOSTNAME>``` for HTTP and HTTPS, e.g.,

    http://cedar.staging.metadatacenter.net
    https://cedar.staging.metadatacenter.net.

The click on ```Save```.

###Export keycloak.json

* In the left menu, on the top, choose CEDAR realm, if it is not already active.
* Click _Clients_ in the left menu
* Click _cedar-angular-app_ from the list
* Click _Installation_ tab
* Select _Keycloak OIDC keycloak.json_ from the dropdown

Copy the content of the text area, paste it into a file named _keycloak.json_ in _$CEDAR_HOME_:

    vi $CEDAR_HOME/keycloak.json
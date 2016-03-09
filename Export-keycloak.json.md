###Access Keycloak admin console

Access the admin console by the corresponding link:

https://auth.metadatacenter.orgx

or 

https://auth.metadatacenter.net

###Export keycloak.json

* In the left menu, on the top, choose CEDAR realm, if it is not already active.
* Click _Clients_ in the left menu
* Click _cedar-angular-app_ from the list
* Click _Installation_ tab
* Select _Keycloak OIDC keycloak.json_ from the dropdown

Copy the content of the text area, paste it into a file named _keycloak.json_ in _$CEDAR_HOME_:

    vi $CEDAR_HOME/keycloak.json
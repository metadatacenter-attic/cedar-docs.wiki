At this moment of the installation only the Keycloak server can be run - the CEDAR servers are not yet configured and built.

We need to access Keycloak in order to:
* Set up an administrator user
* Set up a Realm
* Set up a Client

In order to be able to do this, we will configure Nginx to act as a reverse proxy sending over our plain HTTP request to Keycloak's plain HTTP port.

Subsequently we will disable the HTTP port, and use the HTTPS port instead.
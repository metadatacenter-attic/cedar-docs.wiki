In order to secure the communication between nginx and Keycloak, we need to set up Keycloak to listen to https requests on port 443.

To do that, we need to add a certificate to the underlying JBoss server.

For OS X, in order to keep things simple during development, we will use the pregenerated java keystore file.

On RHEL 6.6 we suppose that we have a staging or live server, so we will generate a certificate, using the keytool. After that, we proceed in the same way is in the case of the OS X system.
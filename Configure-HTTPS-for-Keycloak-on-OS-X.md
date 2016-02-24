
###Make keystore accessible for Keycloak

    goconf
    cp keycloak/keystore/keycloak.jks $KEYCLOAK_HOME/standalone/configuration/

###Modify Keycloak configuration

    cd $KEYCLOAK_HOME/standalone/configuration/
    vi standalone.xml

Locate the _<security-realms>_ element, and add the below to that block

**Note: make sure to replace _secret_ with the actual password!**

    <security-realm name="UndertowRealm">
      <server-identities>
        <ssl>
          <keystore path="keycloak.jks" relative-to="jboss.server.config.dir" keystore-password="CEDAart34##$55" />
        </ssl>
      </server-identities>
    </security-realm>

Locate the _<server name="default-server">_ element, add this line below the default http listener

    <https-listener name="https" socket-binding="https" security-realm="UndertowRealm"/>

Locate the _<socket-binding-group_ element. You probably will need to modify the already existing https port. Change the line to the following:

    <socket-binding name="https" port="${jboss.https.port:8543}"/>

###Verify the configuration

Start the server

    gokk
    ./bin/standalone.sh

You will not be able to test the https port of keycloak from a browser at this moment, so please test it from the command line on the server:

    lynx https://auth.metadatacenter.orgx:8543/

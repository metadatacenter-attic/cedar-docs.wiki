###Make the Keystore accessible for Keycloak

    gocedar
    cd CEDAR_CA
    cp keycloak.jks $KEYCLOAK_HOME/standalone/configuration/

###Modify Keycloak configuration

    cd $KEYCLOAK_HOME/standalone/configuration/
    vi standalone.xml

Locate the _&lt;security-realms&gt;_ element, and add the content below to that block.

**Note: make sure to replace _secret_ with the actual password!**

    <security-realm name="UndertowRealm">
      <server-identities>
        <ssl>
          <keystore path="keycloak.jks" relative-to="jboss.server.config.dir" keystore-password="secret" />
        </ssl>
      </server-identities>
    </security-realm>

Locate the _&lt;server name="default-server"&gt;_ element and add a HTTPS listener to the default HTTP listener as follows:

    <https-listener name="https" socket-binding="https" security-realm="UndertowRealm"/>

Locate the _&lt;socket-binding-group_ element. You probably will need to modify the already existing https port. Change the line to the following:

    <socket-binding name="https" port="${jboss.https.port:8543}"/>

###Verify the configuration

Start the server

    gokk
    ./bin/standalone.sh

You will not be able to test the https port of keycloak from a browser at this moment, so please test it from the command line on the server:

    lynx https://auth.metadatacenter.net:8543/

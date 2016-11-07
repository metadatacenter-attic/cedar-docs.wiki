##Copy the event listener under Keycloak##

    cp $CEDAR_HOME/cedar-keycloak-event-listener/target/cedar-keycloak-event-listener-jar-with-dependencies.jar $KEYCLOAK_HOME/providers/.


##Add provider info to Keycloak config##

Modify the file:
    $KEYCLOAK_HOME/standalone/configuration/standalone.xml

Locate ```<spi name="publicKeyStorage">``` inside ```<subsystem xmlns="urn:jboss:domain:keycloak-server:1.1">```

Add a new spi after the ```publicKeyStorage```

            <spi name="eventsListener">
                <provider name="CEDAR-event-listener" enabled="true">
                    <properties>
                        <property name="userEventList" value="[&quot;LOGIN&quot;]"/>
                        <property name="userEventCallbackURL" value="${env.CEDAR_RESOURCE_SERVER_USER_CALLBACK_URL}"/>
                        <property name="adminResourceList" value="[&quot;USER&quot;]"/>
                        <property name="adminResourceCallbackURL" value="${env.CEDAR_RESOURCE_SERVER_ADMIN_CALLBACK_URL}"/>
                        <property name="apiKey" value="${env.CEDAR_ADMIN_USER_API_KEY}"/>
                        <property name="clientId" value="${env.CEDAR_KEYCLOAK_CLIENT_ID}"/>
                    </properties>
                </provider>
            </spi>

##Find the admin user API KEY##
Run:

    cedarat userProfile-get-admin

Take the value from ````First active API KEY```` and put it into your .bash_profile

Source your profile, or log out and log back

Verify your environment variables with

    cedarenv

Stop and restart keycloak

    killkk
    startkk
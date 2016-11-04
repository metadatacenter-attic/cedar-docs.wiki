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
                        <property name="eventList" value="[&quot;CLIENT_REGISTER&quot;, &quot;REGISTER&quot;, &quot;UPDATE_PROFILE&quot;, &quot;IDENTITY_PROVIDER_FIRST_LOGIN&quot;]"/>
                        <property name="callbackURL" value="${env.CEDAR_RESOURCE_SERVER_USER_CREATION_URL}"/>
                        <property name="apiKey" value="${env.CEDAR_ADMIN_USER_API_KEY}"/>
                        <property name="clientId" value="${env.CEDAR_KEYCLOAK_CLIENT_ID}"/>
                    </properties>
                </provider>
            </spi>

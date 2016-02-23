###Start Keycloak in standalone mode

    gokk
    ./bin/standalone.sh

###Access Keycloak using the browser

In the output, look for a line like the following:

    INFO  [org.wildfly.extension.undertow] (MSC service thread 1-2) WFLYUT0006: Undertow HTTP listener default listening on 127.0.0.1:8080

This will tell you that Keycloak is listening on port 8080, so access it from your browser:

http://auth.metadatacenter.net:8080/
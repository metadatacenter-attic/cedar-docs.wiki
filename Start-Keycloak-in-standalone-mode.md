###Start Keycloak in standalone mode

    gokk
    ./standalone.sh

Look at the console to verify that Keycloak started without any errors. 

One possible source of error is that nginx's default configuration uses port 8080, which we are using as a redirect port.

To determine if this is the case, look for a line like the following in nginx's configuration file (`$NGINX_HOME/nginx.conf`):

    server {
        listen       8080;
        server_name  localhost;

 If it is using port 8080, change it to some other non-conflicting port, eg., 8888:


    server {
        listen       8888;
        server_name  localhost;

Then stop and restart nginx before restarting Keycloak.

###Access Keycloak using the browser

The console output from nginx will contain a  line like the following:

    INFO  [org.wildfly.extension.undertow] (MSC service thread 1-2) WFLYUT0006: Undertow HTTP listener default listening on 127.0.0.1:8080

This confirms that Keycloak is listening on port 8080.
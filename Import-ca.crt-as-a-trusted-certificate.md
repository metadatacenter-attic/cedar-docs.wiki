Nginx will receive the HTTPS calls and will proxy them over to the Java microservices.

In order for those services to trust the requests from Nginx, we need to add our CA certificate to the Java keystore. 
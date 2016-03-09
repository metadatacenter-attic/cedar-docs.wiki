The nginx will receive the https calls and will proxy them over to the java microservices.

In order for those services to trust the requests from nginx, we need to add our ca certificate to the java keystore. 
In order to allow Nginx to respond to HTTPS requests on port 443 we need to add a signed certificate to the server.

We are using Let's Encrypt to generate a signed certificate. If it is not available the steps below describe the process of generating a self-signed certificate.

HOWEVER, Let's Encrypt is the preferred solution and these steps should only be used as a last resort.
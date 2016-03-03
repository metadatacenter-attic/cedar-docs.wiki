###Microservices
The application is made up of several microcomponents. Several of these are publishing a REST API, and in the case they are deployed on the same machine, they will run on different ports.

Please check out the components of our system here:

[[Overview of the CEDAR microservice architecture|Overview of the CEDAR microservice architecture]]

###Reverse Proxy
To have an application which is accessible from the majority of the internet, we wish to use only the standard http and https ports. In order to solve this issues, we use Nginx as a reverse proxy. We have several subdomains pointing to the same IP address, and we proxy the requests using Nginx to different ports based on the subdomains.

You can read more about the concepts here:

https://www.nginx.com/resources/admin-guide/reverse-proxy/
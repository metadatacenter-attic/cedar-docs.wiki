In this step we will discard the configuration that we added previously, and will set up the Nginx to its final configuration.

So as a first step, please remove the previously added block from the Nginx configuration file.

Delete the following content added in the previous step (Configure Nginx for Keycloak on OS X):

    proxy_http_version 1.1; # this is essential for chunked responses to work
    proxy_buffering    off;
    proxy_set_header   X-Real-IP $remote_addr;
    proxy_set_header   X-Scheme $scheme;
    proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header   Host $http_host;

    upstream cedar-backend-auth-http {
      server 127.0.0.1:8080;
    }

    server {
      listen              80;
      server_name         auth.metadatacenter.orgx;
      location / {
          proxy_pass http://cedar-backend-auth-http;
      }
    }

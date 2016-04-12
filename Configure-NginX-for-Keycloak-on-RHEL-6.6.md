Backup the existing nginx configuration:

    sudo cp $NGINX_HOME/conf.d/default.conf $NGINX_HOME/conf.d/default.conf.backup

Edit the configuration file:

    sudo vi $NGINX_HOME/conf.d/default.conf

Add the below content before the existing _server_ block:

_Note: The below content is included in the **http** block of the main configuration file._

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
      server_name         auth.<HOSTNAME>; # Replace <HOSTNAME> with the current host!!!
      location / {
          proxy_pass http://cedar-backend-auth-http;
      }
    }

Replace the ```<HOSTNAME>``` in the ```server_name``` with the host, e.g., ```auth.staging.metadatacenter.net```.

Restart Nginx:

    sudo service nginx restart
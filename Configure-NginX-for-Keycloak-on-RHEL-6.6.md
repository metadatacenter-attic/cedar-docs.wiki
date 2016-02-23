Backup the existing nginx configuration:

    sudo cp /etc/nginx/conf.d/default.conf /etc/nginx/conf.d/default.conf.backup

Edit the configuration file:

    sudo vi /etc/nginx/conf.d/default.conf

Add the below content before the existing _server_ block:

_Note: The below content is included in the **http** block if the main configuration file._

    proxy_http_version 1.1; # this is essential for chunked responses to work
    proxy_buffering    off;
    proxy_set_header   X-Real-IP $remote_addr;
    proxy_set_header   X-Scheme $scheme;
    proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header   Host $http_host;

    upstream cedar-backend-auth-http {
      server 127.0.0.1:8080;
    }

    upstream cedar-backend-auth-https {
      server 127.0.0.1:8543;
    }

    server {
      listen              80;
      server_name         auth.metadatacenter.net;
      location / {
          proxy_pass http://cedar-backend-auth-http;
      }
    }

    server {
      listen              443 ssl;
      ssl_certificate     /usr/local/etc/nginx/ssl/cedar.metadatacenter.net.crt;
      ssl_certificate_key /usr/local/etc/nginx/ssl/cedar.metadatacenter.net.key;
      server_name         auth.metadatacenter.net;
      location / {
          proxy_pass      https://cedar-backend-auth-https;
      }
    }

Restart nginx

    sudo service nginx restart
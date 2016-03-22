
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

    upstream cedar-frontend {
      server 127.0.0.1:4200;
    }

    upstream cedar-backend-template {
      server 127.0.0.1:9001;
    }

    upstream cedar-backend-repo {
      server 127.0.0.1:9002;
    }

    upstream cedar-backend-schema {
      server 127.0.0.1:9003;
    }

    upstream cedar-backend-terminology {
      server 127.0.0.1:9004;
    }

    upstream cedar-backend-user {
      server 127.0.0.1:9005;
    }

    upstream cedar-backend-valuerecommender {
      server 127.0.0.1:9006;
    }

    upstream cedar-backend-resource {
      server 127.0.0.1:9007;
    }

    upstream cedar-backend-auth-https {
      server 127.0.0.1:8543;
    }

    server {
      listen              80;
      server_name         cedar.metadatacenter.net;
      return              301 https://$server_name$request_uri;
    }

    server {
      listen              443 ssl;
      server_name         cedar.metadatacenter.net;
      ssl_certificate     /etc/nginx/ssl/cedar.metadatacenter.net.crt;
      ssl_certificate_key /etc/nginx/ssl/cedar.metadatacenter.net.key;
      location / {
          proxy_pass      http://cedar-frontend;
      }
    }

    server {
      listen              80;
      server_name         template.metadatacenter.net;
      return              301 https://$server_name$request_uri;
    }

    server {
      listen              443 ssl;
      server_name         template.metadatacenter.net;
      ssl_certificate     /etc/nginx/ssl/cedar.metadatacenter.net.crt;
      ssl_certificate_key /etc/nginx/ssl/cedar.metadatacenter.net.key;
      location / {
          proxy_pass      http://cedar-backend-template;
      }
    }

    server {
      listen              80;
      server_name         repo.metadatacenter.net;
      return              301 https://$server_name$request_uri;
    }

    server {
      listen              443 ssl;
      server_name         repo.metadatacenter.net;
      ssl_certificate     /etc/nginx/ssl/cedar.metadatacenter.net.crt;
      ssl_certificate_key /etc/nginx/ssl/cedar.metadatacenter.net.key;
      location / {
          proxy_pass      http://cedar-backend-repo;
      }
    }

    server {
      listen              80;
      server_name         schema.metadatacenter.net;
      return              301 https://$server_name$request_uri;
    }

    server {
      listen              443 ssl;
      server_name         schema.metadatacenter.net;
      ssl_certificate     /etc/nginx/ssl/cedar.metadatacenter.net.crt;
      ssl_certificate_key /etc/nginx/ssl/cedar.metadatacenter.net.key;
      location / {
          proxy_pass      http://cedar-backend-schema;
      }
    }

    server {
      listen              80;
      server_name         terminology.metadatacenter.net;
      return              301 https://$server_name$request_uri;
    }

    server {
      listen              443 ssl;
      server_name         terminology.metadatacenter.net;
      ssl_certificate     /etc/nginx/ssl/cedar.metadatacenter.net.crt;
      ssl_certificate_key /etc/nginx/ssl/cedar.metadatacenter.net.key;
      location / {
          proxy_pass      http://cedar-backend-terminology;
      }
    }

    server {
      listen              80;
      server_name         user.metadatacenter.orgx;
      return              301 https://$server_name$request_uri;
    }

    server {
      listen              443 ssl;
      server_name         user.metadatacenter.orgx;
      ssl_certificate     /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.crt;
      ssl_certificate_key /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.key;
      location / {
          proxy_pass      http://cedar-backend-user;
      }
    }

    server {
      listen              80;
      server_name         valuerecommender.metadatacenter.orgx;
      return              301 https://$server_name$request_uri;
    }

    server {
      listen              443 ssl;
      server_name         valuerecommender.metadatacenter.orgx;
      ssl_certificate     /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.crt;
      ssl_certificate_key /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.key;
      location / {
          proxy_pass      http://cedar-backend-valuerecommender;
      }
    }

    server {
      listen              80;
      server_name         resource.metadatacenter.orgx;
      return              301 https://$server_name$request_uri;
    }

    server {
      listen              443 ssl;
      server_name         resource.metadatacenter.orgx;
      ssl_certificate     /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.crt;
      ssl_certificate_key /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.key;
      location / {
          proxy_pass      http://cedar-backend-resource;
      }
    }

    server {
      listen              80;
      server_name         auth.metadatacenter.net;
      return              301 https://$server_name$request_uri;
    }

    server {
      listen              443 ssl;
      server_name         auth.metadatacenter.net;
      ssl_certificate     /etc/nginx/ssl/cedar.metadatacenter.net.crt;
      ssl_certificate_key /etc/nginx/ssl/cedar.metadatacenter.net.key;
      location / {
          proxy_pass      https://cedar-backend-auth-https;
      }
    }

    server {
      listen              80;
      server_name         cert.metadatacenter.net;
      root                /srv/cedar/cedar-conf/static-content/dev02/cert.metadatacenter.net;
      location / {
          index           index.html;
      }
    }


Restart nginx

    sudo service nginx restart
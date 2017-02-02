###Modify the default config file

Edit the Nginx configuration file. It is located here:

    $NGINX_HOME/nginx.conf

Add the content inside the HTTP block:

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

      upstream cedar-backend-folder {
        server 127.0.0.1:9008;
      }

      upstream cedar-backend-group {
        server 127.0.0.1:9009;
      }

      upstream cedar-backend-submission {
        server 127.0.0.1:9010;
      }

      upstream cedar-backend-worker {
        server 127.0.0.1:9011;
      }

      upstream cedar-backend-auth-https {
        server 127.0.0.1:8543;
      }

      server {
        listen              80;
        server_name         cedar.metadatacenter.orgx;
        return              301 https://$server_name$request_uri;
      }

      server {
        listen              443 ssl;
        server_name         cedar.metadatacenter.orgx;
        ssl_certificate     /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.crt;
        ssl_certificate_key /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.key;
        location / {
            proxy_pass      http://cedar-frontend;
        }
      }

      server {
        listen              80;
        server_name         template.metadatacenter.orgx;
        return              301 https://$server_name$request_uri;
      }

      server {
        listen              443 ssl;
        server_name         template.metadatacenter.orgx;
        ssl_certificate     /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.crt;
        ssl_certificate_key /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.key;
        location / {
            proxy_pass      http://cedar-backend-template;
        }
      }

      server {
        listen              80;
        server_name         repo.metadatacenter.orgx;
        return              301 https://$server_name$request_uri;
      }

      server {
        listen              443 ssl;
        server_name         repo.metadatacenter.orgx;
        ssl_certificate     /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.crt;
        ssl_certificate_key /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.key;
        location / {
            proxy_pass      http://cedar-backend-repo;
        }
      }

      server {
        listen              80;
        server_name         schema.metadatacenter.orgx;
        return              301 https://$server_name$request_uri;
      }

      server {
        listen              443 ssl;
        server_name         schema.metadatacenter.orgx;
        ssl_certificate     /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.crt;
        ssl_certificate_key /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.key;
        location / {
            proxy_pass      http://cedar-backend-schema;
        }
      }

      server {
        listen              80;
        server_name         terminology.metadatacenter.orgx;
        return              301 https://$server_name$request_uri;
      }

      server {
        listen              443 ssl;
        server_name         terminology.metadatacenter.orgx;
        ssl_certificate     /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.crt;
        ssl_certificate_key /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.key;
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
        server_name         folder.metadatacenter.orgx;
        return              301 https://$server_name$request_uri;
      }

      server {
        listen              443 ssl;
        server_name         folder.metadatacenter.orgx;
        ssl_certificate     /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.crt;
        ssl_certificate_key /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.key;
        location / {
            proxy_pass      http://cedar-backend-folder;
        }
      }

      server {
        listen              80;
        server_name         group.metadatacenter.orgx;
        return              301 https://$server_name$request_uri;
      }

      server {
        listen              443 ssl;
        server_name         group.metadatacenter.orgx;
        ssl_certificate     /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.crt;
        ssl_certificate_key /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.key;
        location / {
            proxy_pass      http://cedar-backend-group;
        }
      }

      server {
        listen              80;
        server_name         submission.metadatacenter.orgx;
        return              301 https://$server_name$request_uri;
      }

      server {
        listen              443 ssl;
        server_name         submission.metadatacenter.orgx;
        ssl_certificate     /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.crt;
        ssl_certificate_key /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.key;
        location / {
            proxy_pass      http://cedar-backend-submission;
        }
      }

      server {
        listen              80;
        server_name         worker.metadatacenter.orgx;
        return              301 https://$server_name$request_uri;
      }

      server {
        listen              443 ssl;
        server_name         worker.metadatacenter.orgx;
        ssl_certificate     /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.crt;
        ssl_certificate_key /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.key;
        location / {
            proxy_pass      http://cedar-backend-worker;
        }
      }

      server {
        listen              80;
        server_name         auth.metadatacenter.orgx;
        return              301 https://$server_name$request_uri;
      }

      server {
        listen              443 ssl;
        server_name         auth.metadatacenter.orgx;
        ssl_certificate     /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.crt;
        ssl_certificate_key /usr/local/etc/nginx/ssl/cedar.metadatacenter.orgx.key;
        location / {
            proxy_pass      https://cedar-backend-auth-https;
        }
      }

      server {
        listen              80;
        server_name         cert.metadatacenter.orgx;
        root                /Users/egyedia/Development/git_repos/CEDAR/cedar-conf/static-content/localhost/cert.metadatacenter.orgx;
        location / {
            index           index.html;
        }
      }

###Important 
**Note**: In the last server component make sure to point to the right directory. Replace

    /Users/egyedia/Development/git_repos/CEDAR/

with your own user CEDAR base installation directory directory. (There is no easy way at the moment of writing to use environment variables in the Nginx configuration file.)

If Nginx is running, stop it:

    sudo nginx -s stop 

Then restart it:

    sudo nginx
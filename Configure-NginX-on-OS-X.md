###Modify the default config file

The location of the config file can depend on the method you installed it. For our configuration:

    vi /usr/local/etc/nginx/nginx.conf

Interleave the below content with the original content:

    http {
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
        server 127.0.0.1:9000;
      }

      upstream cedar-backend-repo {
        server 127.0.0.1:9001;
      }

      upstream cedar-backend-schema {
        server 127.0.0.1:9002;
      }

      upstream cedar-backend-terminology {
        server 127.0.0.1:9003;
      }

      server {
        listen              80;
        server_name         cedar.metadatacenter.orgx;
        location / {
            proxy_pass http://cedar-frontend;
        }
      }

      server {
        listen              80;
        server_name         template.metadatacenter.orgx;
        location / {
            proxy_pass http://cedar-backend-template;
        }
      }

      server {
        listen              80;
        server_name         repo.metadatacenter.orgx;
        location / {
            proxy_pass http://cedar-backend-repo;
        }
      }

      server {
        listen              80;
        server_name         schema.metadatacenter.orgx;
        location / {
            proxy_pass http://cedar-backend-schema;
        }
      }

      server {
        listen              80;
        server_name         terminology.metadatacenter.orgx;
        location / {
            proxy_pass http://cedar-backend-terminology;
        }
      }

    }

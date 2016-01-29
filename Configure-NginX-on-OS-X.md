###Modify the default config file

The location of the config file can depend on the method you installed it. For our configuration:

    vi /usr/local/etc/nginx/nginx.conf

Add the below content, keep the original content also (unless you _know_ what you are doing):

    http {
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
    }

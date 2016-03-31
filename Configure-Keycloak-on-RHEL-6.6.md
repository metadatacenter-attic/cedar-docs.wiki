Since we previously set up Nginx to proxy port 80 to the ```auth``` subdomain (e.g., ```auth.metadatacenter.net:80```), we can access it from the browser:

http://auth.metadatacenter.net/
http://auth.cedar-dev1.stanford.edu/

###Set up an administrative user

The above link will redirect to the initial administrative user creation page.

e.g., ```http://auth.metadatacenter.net/auth/```

Please fill in the form with an administrative user name and a strong password. The CEDAR password stash will have a suitable password.

###Log in to the administrative console
After this, log in to the "Administration console" using the link on the page, or this one:

http://auth.metadatacenter.net/auth/admin/

You will see one existing Realm, named "Master". Familiarize yourself with the admin console, if you prefer.
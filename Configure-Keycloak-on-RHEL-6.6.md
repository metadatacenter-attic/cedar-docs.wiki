Since we previously set up Nginx to proxy port 80 to the ```auth``` subdomain (e.g., _auth.metadatacenter.net:80_), we can access it from the browser:

http://auth.metadatacenter.net/

###Set up admin user

The above link will redirect to the initial admin user creation page

http://auth.metadatacenter.net/auth/

Please fill in the form with an admin user name and a strong password, keep these in a safe place (KeepassX for instance)

###Log in to the admin console
After this, log in to the "Administration console" using the link on the page, or this one:

http://auth.metadatacenter.net/auth/admin/

You will see one existing Realm, named "Master". Familiarize yourself with the admin console, if you prefer.
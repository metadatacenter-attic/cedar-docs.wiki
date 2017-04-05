### Create a directory
Create a directory that will hold the components and set ownership to the ```cedar``` user:

    sudo mkdir -p /srv/cedar
    sudo chown -R cedar /srv/cedar

If you plan to use a self signed certificate, create a working directory for SSL certificates (CA = Certificate Authority):

    mkdir /srv/cedar/CEDAR_CA
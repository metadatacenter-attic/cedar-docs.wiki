###Create a directory
Create a directory that will hold the components, set ownership:

    sudo mkdir -p /srv/cedar
    sudo chown -R cedar /srv/cedar

Also create a working directory for certificates (CA = Certificate Authority)

    mkdir /srv/cedar/CEDAR_CA
Install MongoDB database server. One way to do it is using brew:

    sudo mkdir /usr/local/var
    sudo chown -R `whoami` /usr/local/var
    sudo mkdir /data/db
    sudo chown -R `whoami` /data

    brew install mongodb
    
Install the MongoDB database server, preferably using Homebrew:

    sudo mkdir /usr/local/var
    sudo chown -R `whoami` /usr/local/var
    sudo mkdir /data/db
    sudo chown -R `whoami` /data

    brew install mongodb
    
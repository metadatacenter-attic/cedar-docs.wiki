If you are working only on the front end, you can do the following steps to launch all the components of the system in background:

    # MongoDB
    mongod &

    # nginx
    sudo nginx

    # Keycloak
    gokk
    ./bin/standalone.sh &

    # Schema server
    goschema
    mvn play2:run &

    # Repo server
    gorepo
    mvn play2:run &

    # Terminology server
    goterminology
    mvn play2:run &

    # Template server
    gotemplate
    mvn play2:run &

    # User server
    gouser
    mvn play2:run &

    # Template editor
    goeditor
    gulp


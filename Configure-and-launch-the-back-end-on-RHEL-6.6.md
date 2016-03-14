###Configure the template server
Copy keycloak.json file into template server

    cp $CEDAR_HOME/keycloak.json $CEDAR_HOME/cedar-template-server/cedar-template-server-play/conf/.

###Configure the user server
Copy keycloak.json file into template server

    cp $CEDAR_HOME/keycloak.json $CEDAR_HOME/cedar-user-server/cedar-user-server-play/conf/.

###Build the whole project

    goparent
    mvn clean install

    goproject
    mvn clean install -DskipTests=true

###Start the components one by one

    goschema
    mvn play2:run &

    gorepo
    mvn play2:run &

    goterminology
    mvn play2:run &

    gotemplate
    mvn play2:run &

    gouser
    mvn play2:run &


###Verify each component
From the browser, open these pages:

http://template.metadatacenter.net

http://repo.metadatacenter.net

http://schema.metadatacenter.net

http://terminology.metadatacenter.net

http://user.metadatacenter.net


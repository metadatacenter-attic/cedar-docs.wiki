Change to terminology project:
    
    gocedarterminology

###Configure
Edit the Swagger API URL:

    vi conf/application.conf

Change the _swagger.api.basepath_ value:

    swagger.api.basepath="http://terminology.metadatacenter.net"

###Build and launch components one by one:


    cd $CEDAR_HOME/cedar-server-utils
    mvn clean install

    cd $CEDAR_HOME/cedar-template-operations
    mvn clean install

    gocedarschema
    cd ..
    mvn clean install
    gocedarschema
    mvn play2:run &

    gocedarrepo
    cd ..
    mvn clean install
    gocedarrepo
    mvn play2:run &

    gocedarterminology
    cd ..
    mvn clean install
    gocedarterminology
    mvn play2:run &

    gocedartemplate
    cd ..
    mvn clean install -DskipTests=true
    gocedartemplate
    mvn play2:run &

###Verify each component
From the browser, open these pages:

http://template.metadatacenter.net

http://repo.metadatacenter.net

http://schema.metadatacenter.net

http://terminology.metadatacenter.net


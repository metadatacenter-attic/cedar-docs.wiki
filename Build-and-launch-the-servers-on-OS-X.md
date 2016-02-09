###Build and launch components one by one:

    cd $CEDAR_HOME/cedar-server-utils
    mvn clean install

    cd $CEDAR_HOME/cedar-template-operations
    mvn clean install

    gocedarschema
    cd ..
    mvn clean install
    gocedarschema
    mvn play2:run

    gocedarrepo
    cd ..
    mvn clean install
    gocedarrepo
    mvn play2:run

    gocedarterminology
    cd ..
    mvn clean install
    gocedarterminology
    mvn play2:run

    gocedartemplate
    cd ..
    mvn clean install -DskipTests=true
    gocedartemplate
    mvn play2:run

###Verify each component
From the browser, open these pages:

http://template.metadatacenter.orgx

http://repo.metadatacenter.orgx

http://schema.metadatacenter.orgx

http://terminology.metadatacenter.orgx
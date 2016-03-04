###Configure the terminology server
Change to terminology project:
    
    goterminology

Edit the Swagger API URL:

    vi conf/application.conf

Change the _swagger.api.basepath_ value:

    swagger.api.basepath="https://terminology.metadatacenter.net"

###Configure the template server
Change to template project:

    gotemplate

Create the keycloak.json file:
    
    vi conf/keycloak.json

Paste the content exported from Keycloak Admin console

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


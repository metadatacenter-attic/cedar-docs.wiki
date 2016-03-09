###Check the status of components

    cedargs

All the repos should be up to date. If not, please pull them.

**Note:** please make sure, that you are on the **develop** branch with all your repositories, this is the default branch for all the repos.

If you want to test a specific feature, you should switch to that branch, of course.

###Configure the terminology server
Change to terminology project:
    
    goterminology

Edit the Swagger API URL:

    vi conf/application-include-swagger.conf

Change the _swagger.api.basepath_ value:

    basepath="https://terminology.metadatacenter.orgx"

###Configure the template server
Change to template project:

    gotemplate

Copy keycloak.json file into template server

    cp $CEDAR_HOME/keycloak.json $CEDAR_HOME/cedar-template-server/cedar-template-server-play/conf/.

###Configure the user server
Change to template project:

    gouser

Copy keycloak.json file into template server

    cp $CEDAR_HOME/keycloak.json $CEDAR_HOME/cedar-user-server/cedar-user-server-play/conf/.

###Build the whole project

    goparent
    #mvnci , or
    mvn clean install

    goproject
    #mvncit , or
    mvn clean install -DskipTests=true

###Start the components one by one

    gotemplate
    #mvnp2r & , or
    mvn play2:run &

    gorepo
    mvn play2:run &

    goschema
    mvn play2:run &

    goterminology
    mvn play2:run &

    gouser
    mvn play2:run &


Terminology service will load ontology data in the background, and logging information to your console. If you press enter, you get your prompt back, but probably you will need a new terminal window for the following operations.

###Verify each component
From the browser, open these pages:

http://template.metadatacenter.orgx

http://repo.metadatacenter.orgx

http://schema.metadatacenter.orgx

http://terminology.metadatacenter.orgx

http://user.metadatacenter.orgx

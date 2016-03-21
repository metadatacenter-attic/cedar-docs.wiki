###Check the status of components

    cedargs

All the repos should be up to date. If not, please pull them.

**Note:** please make sure, that you are on the **develop** branch with all your repositories, this is the default branch for all the repos.

If you want to test a specific feature, you should switch to that branch, of course.

###Configure the template server
Copy keycloak.json file into template server

    cp $CEDAR_HOME/keycloak.json $CEDAR_HOME/cedar-template-server/cedar-template-server-play/conf/.

###Configure the user server
Copy keycloak.json file into template server

    cp $CEDAR_HOME/keycloak.json $CEDAR_HOME/cedar-user-server/cedar-user-server-play/conf/.

###Configure the resource server
Copy keycloak.json file into template server

    cp $CEDAR_HOME/keycloak.json $CEDAR_HOME/cedar-resource-server/cedar-resource-server-play/conf/.

###Build the whole project

    goparent
    #mvnci , or
    mvn clean install

    goproject
    #mvncit , or
    mvn clean install -DskipTests=true

###Start the components one by one
You could run the following commands from several terminal windows, or add the _&_ after ach of them, and run in one terminal:

    startrepo

    startresource

    startschema

    starttemplate

    startterminology

    startuser

    startvaluerecommender


Terminology service will load ontology data in the background, and logging information to your console. If you press enter, you get your prompt back, but probably you will need a new terminal window for the following operations.

###Verify each component
From the browser, open these pages:

http://repo.metadatacenter.orgx

http://resource.metadatacenter.orgx

http://schema.metadatacenter.orgx

http://template.metadatacenter.orgx

http://terminology.metadatacenter.orgx

http://user.metadatacenter.orgx

http://valuerecommender.metadatacenter.orgx

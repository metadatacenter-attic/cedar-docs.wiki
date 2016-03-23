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

    startrepo

    startresource

    startschema 

    starttemplate

    startterminology

    startuser

    startvaluerecommender


###Verify each component
From the browser, open these pages:

http://repo.metadatacenter.net

http://resource.metadatacenter.net

http://schema.metadatacenter.net

http://template.metadatacenter.net

http://terminology.metadatacenter.net

http://user.metadatacenter.net

http://valuerecommender.metadatacenter.net

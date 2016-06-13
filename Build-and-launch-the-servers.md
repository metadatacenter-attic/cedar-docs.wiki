###Check the status of components

    cedargstatus

All the repos should be up to date. If not, please pull them as follows:

   cedargpull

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

###Configure the folder server
Copy keycloak.json file into folder server

    cp $CEDAR_HOME/keycloak.json $CEDAR_HOME/cedar-folder-server/cedar-folder-server-play/conf/.

###Configure the admin tools
Copy keycloak.json file into admin tools

    cp $CEDAR_HOME/keycloak.json $CEDAR_HOME/cedar-admin-tools/src/main/resources/.

###Build the whole project

    goparent
    #mci , or
    mvn clean install

    goproject
    #mcit , or
    mvn clean install -DskipTests=true

###Start the components one by one
The following commands can be used to start each service:

    startfolder

    startrepo

    startresource

    startschema

    starttemplate

    startterminology

    startuser

    startvaluerecommender


Terminology service will load ontology data in the background, and logging information to your console. If you press enter, you get your prompt back, but probably you will need a new terminal window for the following operations.  If you get the error 'Server already started ("RUNNING_PID" file found)', then first delete the RUNNING_PID and start again.  It can probably be found in the <repo>-server-play directory.

###Verify each component
From the browser, open these pages:

http://folder.metadatacenter.orgx or http://folder.metadatacenter.net

http://repo.metadatacenter.orgx or http://repo.metadatacenter.net

http://resource.metadatacenter.orgx or http://resource.metadatacenter.net

http://schema.metadatacenter.orgx or http://schema.metadatacenter.net

http://template.metadatacenter.orgx or http://template.metadatacenter.net

http://terminology.metadatacenter.orgx or http://terminology.metadatacenter.net

http://user.metadatacenter.orgx or http://user.metadatacenter.net

http://valuerecommender.metadatacenter.orgx or http://valuerecommender.metadatacenter.net

Alternatively, type in the command cedarss to get a summary of the server status.

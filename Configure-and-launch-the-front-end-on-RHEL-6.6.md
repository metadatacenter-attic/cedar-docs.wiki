###Copy keycloak.json
Copy keycloak.json file into template editor

    cp $CEDAR_HOME/keycloak.json $CEDAR_HOME/cedar-template-editor/app/.

###Go to front end home directory

    goeditor

###Install dependencies
Install all the project dependencies (you only need to do this once):

    npm install

###Generate ontology cache
Generating Ontology and Value Set caches (you only need to do this when something changes in the source of the cache)

    gulp cache-ontologies
    gulp cache-value-sets

###Start the server
By passing the _dev02_ parameter, the corresponding gulp task will start, which will make the necessary modifications to the configuratiuon files.

####Interactive mode

    gulp dev02

####As a background task

    gulp dev02 > stdout.txt 2> stderr.txt &

###Verify
Verify the application from the browser

http://cedar.metadatacenter.net/
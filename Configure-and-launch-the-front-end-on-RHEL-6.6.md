Change to UI project:
    
    cd $CEDAR_HOME/cedar-template-editor/

###Configure
Edit the REST API Endpoint URL:

    vi app/config/url-service.conf.json

Change the _cedarRestAPI_ value:

    var cedarRestAPI = 'http://template.metadatacenter.net';

Edit the gulpfile:

    vi ./gulpfile.js

Change the livereload value:

    gulp.task('server', function() {
    ...
                livereload: false,

###Install dependencies
Install all the project dependencies (you only need to do this once):

    npm install


###Generate ontology cache
Generating Ontology and Value Set caches (you only need to do this when something changes in the source of the cache)

    gulp cache-ontologies
    gulp cache-value-sets

###Start the server
Interactively
    
    gulp

Or as a background task

    gulp > stdout.txt 2> stderr.txt &

###Verify
Verify the application from the browser

http://cedar.metadatacenter.net/
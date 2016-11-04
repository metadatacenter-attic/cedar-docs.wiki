###Start the components all at once

    startall

###Start the components one by one
The following commands can be used to start each service:

    startfolder

    startgroup

    startrepo

    startresource

    startschema

    starttemplate

    startterminology

    startuser

    startvaluerecommender


Terminology service will load ontology data in the background, and logging information to your console. If you press enter, you get your prompt back, but probably you will need a new terminal window for the following operations.  If you get the error 'Server already started ("RUNNING_PID" file found)', then first delete the ```RUNNING_PID``` and start again.  It can probably be found in the ```<repo>-server-play``` directory.

###Verify each component
From the browser, open these pages:

http://folder.metadatacenter.orgx or http://folder.metadatacenter.net

http://group.metadatacenter.orgx or http://group.metadatacenter.net

http://repo.metadatacenter.orgx or http://repo.metadatacenter.net

http://resource.metadatacenter.orgx or http://resource.metadatacenter.net

http://schema.metadatacenter.orgx or http://schema.metadatacenter.net

http://template.metadatacenter.orgx or http://template.metadatacenter.net

http://terminology.metadatacenter.orgx or http://terminology.metadatacenter.net

http://user.metadatacenter.orgx or http://user.metadatacenter.net

http://valuerecommender.metadatacenter.orgx or http://valuerecommender.metadatacenter.net

Alternatively, type in the command ```cedarss``` to get a summary of the server status.

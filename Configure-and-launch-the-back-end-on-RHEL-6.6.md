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

	cd $CEDAR_HOME/cedar-schema-server
	mvn clean install
	cd cedar-schema-server-play
	mvn play2:run &

	cd $CEDAR_HOME/cedar-repo-server
	mvn clean install
	cd cedar-repo-server-play
	mvn play2:run &

	cd $CEDAR_HOME/cedar-terminology-server
	mvn clean install
	cd cedar-terminology-server-play
	mvn play2:run &

	cd $CEDAR_HOME/cedar-template-server
	mvn clean install -DskipTests=true
	cd cedar-template-server-play
	mvn play2:run &

###Verify each component
From the browser, open these pages:

http://template.metadatacenter.net

http://repo.metadatacenter.net

http://schema.metadatacenter.net

http://terminology.metadatacenter.net


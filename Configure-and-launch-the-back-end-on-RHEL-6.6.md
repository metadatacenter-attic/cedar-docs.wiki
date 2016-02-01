###Build and launch components one by one:

	cd $CEDAR_HOME/cedar-server-utils
	mvn clean install

	cd $CEDAR_HOME/cedar-template-operations
	mvn clean install

	cd $CEDAR_HOME/cedar-schema-server
	mvn clean install
	cd cedar-schema-server-play
	mvn play2:run

	cd $CEDAR_HOME/cedar-repo-server
	mvn clean install
	cd cedar-repo-server-play
	mvn play2:run

	cd $CEDAR_HOME/cedar-template-server
	mvn clean install -DskipTests=true
	cd cedar-template-server-play
	mvn play2:run

###Launch template server
Change to template server directory

    cd /srv/cedar/cedar-template-server/cedar-template-server-play/

Launch the template server

    mvn play2:run &

Verify if it is accessible from a browser

http://data.metadatacenter.net/

###Launch repo server
Change to repo server directory

    cd /srv/cedar/cedar-template-server/cedar-repo-server-play/

Launch the repo server

    mvn play2:run &

Verify if it is accessible from a browser

http://repo.metadatacenter.net/

###Launch schema server
Change to schema server directory

    cd /srv/cedar/cedar-template-server/cedar-schema-server-play/

Launch the schema server

    mvn play2:run &

Verify if it is accessible from a browser

http://schema.metadatacenter.net/
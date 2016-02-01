###Build the code
Change to the back end directory

    cd /srv/cedar/cedar-template-server/

Build the code

    mvn clean install -DskipTests=true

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
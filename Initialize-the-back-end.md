##Cedar Admin Tool commands##

You must run this commands to initialize the back end:

    cedarat system-reset confirm

If you are doing a server code upgrade, and you want to get rid of the old data, you could run the same command as above. Please be aware, that this command will erase all the data from all storages (Neo4J, MongoDB), and will reinitialize the system.

The command ```cedarat userProfile-get-admin``` can be used to test if the tool is able to read the profile of ```cedar-admin``` user from Keycloak. This is necessary to execute the Neo4J related operations.
You should run these commands to initialize the back end

    initMongoDB
    createAdminUserProfile
    createFolderServerGlobalObjects

If you are doing a server code upgrade, and you want to get rid of the old data, you could run these commands:

    wipeMongoData
    initMongoDB
    createAdminUserProfile
    wipeNeo4jData
    createFolderServerGlobalObjects

The command ```getAdminUserKeycloakProfile``` can be used to test if the tool is able to read the profile of ```cedar-admin``` user from Keycloak. This is necessary to execute the Neo4J related operations.
===Cedar Admin Tool commands===

You should run these commands to initialize the back end

    cedarat initMongoDB
    cedarat createAdminUserProfile
    cedarat createFolderServerGlobalObjects

If you are doing a server code upgrade, and you want to get rid of the old data, you could run these commands:

    cedarat wipeMongoData confirm
    cedarat initMongoDB
    cedarat createAdminUserProfile
    cedarat wipeNeo4jData confirm
    cedarat createFolderServerGlobalObjects

The command ```cedarat getAdminUserKeycloakProfile``` can be used to test if the tool is able to read the profile of ```cedar-admin``` user from Keycloak. This is necessary to execute the Neo4J related operations.
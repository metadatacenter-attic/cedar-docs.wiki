###Introduction
The project has some dependencies on the environment that is installed onto.

Currently this mainly means that we are using:
* different REST API base paths
* different BioPortal API keys
* different Swagger URLs for REST API documentation

for the different environments.
Some of these are handled on the client code by _gulp_, some are handled in the server code.
In order to have this automated, Maven profiles are used.

The Maven profile that is used as a default is stored in the _CEDAR_MAVEN_PROFILE_ environment variable, and it should be already set based on this guide.

###Update ~/.m2/settings.xml
The profile definitions are stored in the global maven settings file.

Edit the file:

    vi ~/.m2/settings.xml

The file should at least contain the following:

    <settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
              xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
              xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">

      <profiles>
        <profile>
          <id>cedar-dev</id>
          <properties>
            <cedar.profile.dir>cedar-dev</cedar.profile.dir>
          </properties>
        </profile>
        <profile>
          <id>cedar-dev01</id>
          <properties>
            <cedar.profile.dir>cedar-dev01</cedar.profile.dir>
          </properties>
        </profile>
        <profile>
          <id>cedar-dev02</id>
          <properties>
            <cedar.profile.dir>cedar-dev02</cedar.profile.dir>
          </properties>
        </profile>
      </profiles>

      <activeProfiles>
        <activeProfile>${env.CEDAR_MAVEN_PROFILE}</activeProfile>
      </activeProfiles>

    </settings>
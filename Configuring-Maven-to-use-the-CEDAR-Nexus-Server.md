CEDAR artifacts are hosted on [BMIR's Nexus server](https://nexus.bmir.stanford.edu/).

A user called <tt>cedar</tt> that has administrative access on this server. The password is in the CEDAR password stash.

To use this Nexus server for releases create a Maven settings file (typically located in <tt>~/.m2/settings.xml</tt>) with the following content:

    
    <settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
              xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
              xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                              http://maven.apache.org/xsd/settings-1.0.0.xsd">
    
      <profiles>
        <profile>
          <id>bmir</id>

          <repositories>
            <repository>
              <id>bmir-nexus-snapshots</id>
              <url>https://nexus.bmir.stanford.edu/content/repositories/snapshots</url>
            </repository>
            <repository>
              <id>bmir-nexus-releases</id>
              <url>https://nexus.bmir.stanford.edu/content/repositories/releases</url>
            </repository>
          </repositories>
    
        </profile>
    
      </profiles>
    
       <activeProfiles>
        <activeProfile>bmir</activeProfile>
      </activeProfiles>
    
      <servers>
    
        <server>
          <id>bmir-nexus-snapshots</id>
          <username>cedar</username>
          <password>PASSWORD HERE</password>
        </server>
    
        <server>
          <id>bmir-nexus-releases</id>
          <username>cedar</username>
          <password>PASSWORD HERE</password>
        </server>
    
      </servers>
    </settings>

The following distribution management section should also appear in the CEDAR parent Maven POM:
    
      <distributionManagement>
    
        <snapshotRepository>
          <id>bmir-nexus-snapshots</id>
          <url>https://nexus.bmir.stanford.edu/content/repositories/snapshots</url>
        </snapshotRepository>
    
        <repository>
          <id>bmir-nexus-releases</id>
          <url>https://nexus.bmir.stanford.edu/content/repositories/releases</url>
        </repository>
    
      </distributionManagement>

###Create a directory
Create a directory that will hold the components, and switch there:

    mkdir /srv/cedar

###Needed repos
The following repos are needed to run the application:

* https://github.com/metadatacenter/cedar-server-utils.git
* https://github.com/metadatacenter/cedar-template-operations.git
* https://github.com/metadatacenter/cedar-repo-server.git
* https://github.com/metadatacenter/cedar-schema-server.git
* https://github.com/metadatacenter/cedar-template-server.git
* https://github.com/metadatacenter/cedar-template-editor.git
* https://github.com/metadatacenter/cedar-terminology-server.git


There are several ways to download it:

* download from GitHub as an archive
* save from GitHub using their desktop application
* clone it from GitHub
* export it from GitHub using the subversion support

###Downloading the components using subversion

Install subversion:

    yum install svn

Export the repos:

    cd $CEDAR_HOME
    svn export https://github.com/metadatacenter/cedar-server-utils/trunk cedar-server-utils
    svn export https://github.com/metadatacenter/cedar-template-operations/trunk cedar-template-operations
    svn export https://github.com/metadatacenter/cedar-repo-server/trunk cedar-repo-server
    svn export https://github.com/metadatacenter/cedar-schema-server/trunk cedar-schema-server
    svn export https://github.com/metadatacenter/cedar-template-server/trunk cedar-template-server
    svn export https://github.com/metadatacenter/cedar-template-editor/trunk cedar-template-editor
    svn export https://github.com/metadatacenter/cedar-terminology-server/trunk cedar-terminology-server
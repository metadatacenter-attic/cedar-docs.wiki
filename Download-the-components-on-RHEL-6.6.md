###Needed repos
The following repos form the whole set of the applications. However not all of them are absolutely needed to build the application. You could download them all, or just the needed ones:

* https://github.com/metadatacenter/cedar-auth.git
* https://github.com/metadatacenter/cedar-conf.git - configuration data, not needed for build, but needed otherwise
* https://github.com/metadatacenter/cedar-docs.git - documentation, not needed for build
* https://github.com/metadatacenter/cedar-project.git
* https://github.com/metadatacenter/cedar-repo-server.git
* https://github.com/metadatacenter/cedar-schema-server.git
* https://github.com/metadatacenter/cedar-server-utils.git
* https://github.com/metadatacenter/cedar-template-editor.git
* https://github.com/metadatacenter/cedar-template-server.git
* https://github.com/metadatacenter/cedar-terminology-server.git

There are several ways to download it:

* download from GitHub as an archive
* save from GitHub using their desktop application
* clone it from GitHub
* export it from GitHub using the subversion support

###Downloading the components using subversion

We chose this solution, because this way it is impossible to push changes that were made on a dev/prod environment back to github. But of course, if you prefer, you can clone the repos using git.

Install subversion:

    yum install svn

Export the repos:

    gocedar

    svn export https://github.com/metadatacenter/cedar-auth/trunk cedar-auth
    svn export https://github.com/metadatacenter/cedar-conf/trunk cedar-conf
    svn export https://github.com/metadatacenter/cedar-docs/trunk cedar-docs
    svn export https://github.com/metadatacenter/cedar-project/trunk cedar-project
    svn export https://github.com/metadatacenter/cedar-repo-server/trunk cedar-repo-server
    svn export https://github.com/metadatacenter/cedar-schema-server/trunk cedar-schema-server
    svn export https://github.com/metadatacenter/cedar-server-utils/trunk cedar-server-utils
    svn export https://github.com/metadatacenter/cedar-template-editor/trunk cedar-template-editor
    svn export https://github.com/metadatacenter/cedar-template-server/trunk cedar-template-server
    svn export https://github.com/metadatacenter/cedar-terminology-server/trunk cedar-terminology-server

**Note**: The _cedar-conf_ repo is private, you will need to provide a user and password in order to download
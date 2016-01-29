Below we present the projects and the modules that are needed to run the CEDAR server on a developer machine

###Legend

    [project]
      (module)
       ^
       | depends on

###Overview

    [cedar-server-utils]
       ^   
       |
    [cedar-template-operations] <-----------------------------------------------
       ^                                     |                                 |
       |                                     |                                 |
    [cedar-template-server]         [cedar-repo-server]         [cedar-schema-server]
      (cedar-template-server-core)    (cedar-repo-server-core)    (cedar-schema-server-core)
      (cedar-template-server-play)    (cedar-repo-server-play)    (cedar-schema-server-play)


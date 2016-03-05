###Configure aliases to server directories
Again, this step is optional. It lets you easily change to the directories to locations where the different components can be launched from.

Add the following lines to your _.bash_profile_:

    #CEDAR aliases
    alias gocedar='cd $CEDAR_HOME'
    alias gotemplate='cd $CEDAR_HOME/cedar-template-server/cedar-template-server-play'
    alias gorepo='cd $CEDAR_HOME/cedar-repo-server/cedar-repo-server-play'
    alias goschema='cd $CEDAR_HOME/cedar-schema-server/cedar-schema-server-play'
    alias goterminology='cd $CEDAR_HOME/cedar-terminology-server/cedar-terminology-server-play'
    alias gouser='cd $CEDAR_HOME/cedar-user-server/cedar-user-server-play'
    alias goeditor='cd $CEDAR_HOME/cedar-template-editor'
    alias goproject='cd $CEDAR_HOME/cedar-project'
    alias goparent='cd $CEDAR_HOME/cedar-parent'
    alias goconf='cd $CEDAR_HOME/cedar-conf'
    alias gokk='cd $CEDAR_HOME/keycloak'
    alias cedargs='$CEDAR_HOME/cedar-conf/bin/gitstatus.sh'
    alias cedarss='$CEDAR_HOME/cedar-conf/bin/cedarstatus.sh'
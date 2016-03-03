###Configure environment variables

This is not a mandatory step but we use these variables throughout this guide, so it is recommended to do so. Edit

    ~/.bash_profile

Add the following lines:

    # Cedar home
    export CEDAR_HOME=~/Development/git_repos/CEDAR/
    #Keycloak home
    export KEYCLOAK_HOME=$CEDAR_HOME/keycloak/
    #NginX home
    export NGINX_HOME=/usr/local/etc/nginx/

The CEDAR base directory can be any of your choice, but make sure you create the given directory and that you have full access to.

If you want to have this variable in the current session, load the file:

    source ~/.bash_profile

###Configure aliases to server directories
Again, this step is optional. It lets you easily change to the directories to locations where the different components can be launched from.

Add the following lines to your _.bash_profile_:

    #Cedar aliases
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
    alias gitstatus='$CEDAR_HOME/cedar-conf/bin/gitstatus.sh'
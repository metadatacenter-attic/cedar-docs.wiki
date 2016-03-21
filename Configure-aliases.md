###Configure aliases to server directories
At the previous step we included a script into our _.bash_profile_ with all the aliases that we will use throughout this guide. The lines were:

    #Include CEDAR aliases
    source $CEDAR_HOME/cedar-util/bin/profile_include.sh

Make sure that the inclusions work.

You could try by executing:

    gocedar

This should take you to the CEDAR root directory. You can verify this by executing:

    pwd
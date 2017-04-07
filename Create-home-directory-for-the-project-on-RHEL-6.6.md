### Create a directory
Create a directory that will hold the components and set ownership to the ```cedar``` user.

**Suggestion**: If it is possible, do not include a space in the path. It will make things much simpler this way (there will be no need for path escaping):

    sudo mkdir -p /srv/cedar
    sudo chown -R cedar /srv/cedar

First create a public key:

```
ssh-keygen -t rsa -C metadatacenter@gmail.com
```

A public key will be created in the ```~cedar/.ssh/id_rsa.pub``` file. Leave the passphrase blank.

Log on to GitHub as ```cedaradmin``` and copy the contents of the public key file to GitHub via ```Settings->SSH Keys->New SSH key```.

Test with ```ssh -T git@github.com```. If successful you should get a message like:

```
Hi cedaradmin! You've successfully authenticated, but GitHub does not provide shell access.
```

Clone all the CEDAR repositories:

```
cd /srv/cedar

git clone git@github.com:metadatacenter/cedar-admin-tool.git
git clone git@github.com:metadatacenter/cedar-conf.git
git clone git@github.com:metadatacenter/cedar-docs.git
git clone git@github.com:metadatacenter/cedar-folder-server.git
git clone git@github.com:metadatacenter/cedar-group-server.git
git clone git@github.com:metadatacenter/cedar-model.git
git clone git@github.com/metadatacenter/cedar-keycloak-event-listener.git
git clone git@github.com:metadatacenter/cedar-parent.git
git clone git@github.com:metadatacenter/cedar-project.git
git clone git@github.com:metadatacenter/cedar-repo-server.git
git clone git@github.com:metadatacenter/cedar-resource-server.git
git clone git@github.com:metadatacenter/cedar-schema-server.git
git clone git@github.com:metadatacenter/cedar-server-core-library.git
git clone git@github.com:metadatacenter/cedar-submission-server.git
git clone git@github.com:metadatacenter/cedar-template-editor.git
git clone git@github.com:metadatacenter/cedar-template-server.git
git clone git@github.com:metadatacenter/cedar-terminology-server.git
git clone git@github.com:metadatacenter/cedar-user-server.git
git clone git@github.com:metadatacenter/cedar-util.git
git clone git@github.com:metadatacenter/cedar-valuerecommender-server.git
git clone git@github.com:metadatacenter/cedar-worker-server.git
```
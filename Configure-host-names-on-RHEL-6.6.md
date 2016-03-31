### Set up DNS
If you have access to the domain's DNS server, define records for each of the domains listed on the [[Configure host names|Configure host names]] page, but with **.net** as the top level domain.

Each CEDAR server will require an entry.

All the entries should point to the same IP address, which in the case of cedar.metadatacenter.net is 71.67.213.120.

### Set up local hosts file
If you do not have access to the domain's DNS server, just add the hostnames to your client machine's ```/etc/hosts``` file, pointing to the IP address of the host machine.

For the CEDAR public test site this looks like the following:

    71.67.213.120   auth.metadatacenter.net
    71.67.213.120   cedar.metadatacenter.net
    71.67.213.120   cert.metadatacenter.net
    71.67.213.120   repo.metadatacenter.net
    71.67.213.120   resource.metadatacenter.net
    71.67.213.120   schema.metadatacenter.net
    71.67.213.120   template.metadatacenter.net
    71.67.213.120   terminology.metadatacenter.net
    71.67.213.120   user.metadatacenter.net
    71.67.213.120   valuerecommender.metadatacenter.net

For the ```cedar-dev1.stanford.edu``` site it looks like this:

    171.67.213.112   auth.cedar-dev1.stanford.edu
    171.67.213.112   cedar.cedar-dev1.stanford.edu
    171.67.213.112   cert.cedar-dev1.stanford.edu
    171.67.213.112   repo.cedar-dev1.stanford.edu
    171.67.213.112   resource.cedar-dev1.stanford.edu
    171.67.213.112   schema.cedar-dev1.stanford.edu
    171.67.213.112   template.cedar-dev1.stanford.edu
    171.67.213.112   terminology.cedar-dev1.stanford.edu
    171.67.213.112   user.cedar-dev1.stanford.edu
    171.67.213.112   valuerecommender.cedar-dev1.stanford.edu

_Note:_ The application will be available just from those machines where the hosts file is modified!
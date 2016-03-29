### Set up DNS
If you have access to the domain's DNS server, define records for each of the domains listed on the previous page [[Configure host names|Configure host names]], but with **.net** as the top level domain.

Each CEDAR server will require an entry.

All the entries should point to the same IP, which in the case of cedar.metadatacenter.net is 71.67.213.120.

### Set up local hosts file
If you do not have access to the domain's DNS server, just add the hostnames to your client machine's ```/etc/hosts``` file, pointing to the same IP address.

Paste the following lines to the end of this file:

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

_Note:_ The application will be available just from those machines where the hosts file is modified!
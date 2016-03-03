### Set up DNS
If you have access to your DNS, define the following A records:
* cedar.metadatacenter.net
* template.metadatacenter.net
* repo.metadatacenter.net
* schema.metadatacenter.net
* terminology.metadatacenter.net
* auth.metadatacenter.net
* cert.metadatacenter.net
* user.metadatacenter.net

pointing to the same IP: 71.67.213.120

### Set up local hosts file
If you do not have access to the DNS, just add the hostnames to your client machines hosts file, pointing to the same IP.
The host file is as follows:

* Windows: C:\Windows\System32\drivers\etc\hosts
* *nix: /etc/hosts

Paste the following lines to the end of this file:

    71.67.213.120   cedar.metadatacenter.net
    71.67.213.120   template.metadatacenter.net
    71.67.213.120   repo.metadatacenter.net
    71.67.213.120   schema.metadatacenter.net
    71.67.213.120   terminology.metadatacenter.net
    71.67.213.120   auth.metadatacenter.net
    71.67.213.120   cert.metadatacenter.net
    71.67.213.120   user.metadatacenter.net

_Note:_ The application will be available just from those machines where the hosts file is modified!
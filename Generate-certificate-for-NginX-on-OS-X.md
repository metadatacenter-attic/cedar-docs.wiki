The certificates are already available in the _cedar-conf_ repo, but if you need, you can generate them using the corresponding guide for RHEL 6.6

###Make the certificate and key available to NginX

    sudo mkdir $NGINX_HOME/ssl
    goconf

    cp certificate/localhost/cedar.metadatacenter.orgx.crt $NGINX_HOME/ssl
    cp certificate/localhost/cedar.metadatacenter.orgx.key $NGINX_HOME/ssl


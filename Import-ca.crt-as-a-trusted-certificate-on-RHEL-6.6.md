###Change to ca working directory

    gocedar
    cd CEDAR_CA/
    
###Locate the cacert file

    java -version
    locate cacerts

###Import root cert

    sudo chmod a+w /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.65-0.b17.el6_7.x86_64/jre/lib/security/cacerts
    keytool -import -alias metadatacenter.net -keystore /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.65-0.b17.el6_7.x86_64/jre/lib/security/cacerts -file ./ca.crt

The password should be _changeit_

###Useful, if mistakes were made

    keytool -list -keystore /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.65-0.b17.el6_7.x86_64/jre/lib/security/cacerts

    keytool -delete -noprompt -alias alias  -keystore /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.65-0.b17.el6_7.x86_64/jre/lib/security/cacerts


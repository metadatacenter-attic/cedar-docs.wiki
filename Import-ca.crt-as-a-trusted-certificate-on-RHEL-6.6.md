###Change to ca working directory

    gocedar
    cd CEDAR_CA/
    
###Locate the cacert file

Find out the currently active java version:

    java -version

####Locate cacerts file

Locate the corresponding cacert file, based on the Java version (pick the cacerts that has the proper Java version in its path):

    locate cacerts

You will need an up-to-date _locate_ index for this to run. If you encounter an error message running locate, please proceed as the message says.

####Alternative way of locating the cacerts file

    sudo find / -type f -name cacerts

###Import root cert

    sudo chmod a+w /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.65-0.b17.el6_7.x86_64/jre/lib/security/cacerts
    keytool -import -alias metadatacenter.net -keystore /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.65-0.b17.el6_7.x86_64/jre/lib/security/cacerts -file ./ca.crt

The password should be _changeit_

###Useful, if mistakes were made

    keytool -list -keystore /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.65-0.b17.el6_7.x86_64/jre/lib/security/cacerts

    keytool -delete -noprompt -alias alias  -keystore /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.65-0.b17.el6_7.x86_64/jre/lib/security/cacerts


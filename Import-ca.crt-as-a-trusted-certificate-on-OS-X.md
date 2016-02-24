###Change to ca working directory

    goconf
    cd static-content/localhost/cert.metadatacenter.orgx
    
###Locate the cacert file

    java -version
    locate cacerts

###Import root cert

    keytool -import -alias metadatacenter.orgx -keystore /Library/Java/JavaVirtualMachines/jdk1.8.0_60.jdk/Contents/Home/jre/lib/security/cacerts -file ./ca-metadatacenter.orgx.crt

The password should be _changeit_

###Useful, if mistakes were made

    keytool -list -keystore /Library/Java/JavaVirtualMachines/jdk1.8.0_60.jdk/Contents/Home/jre/lib/security/cacerts

    keytool -delete -noprompt -alias alias -keystore /Library/Java/JavaVirtualMachines/jdk1.8.0_60.jdk/Contents/Home/jre/lib/security/cacerts


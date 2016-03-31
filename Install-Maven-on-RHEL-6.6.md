Add custom repository for Maven:

    wget http://repos.fedorapeople.org/repos/dchen/apache-maven/epel-apache-maven.repo -O /etc/yum.repos.d/epel-apache-maven.repo

Fix the release value:

    sed -i s/\$releasever/6/g /etc/yum.repos.d/epel-apache-maven.repo

Install Maven:

    yum install apache-maven

Check that Maven in using the correct version of Java:

    mvn -version
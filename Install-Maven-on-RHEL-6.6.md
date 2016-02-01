Add custom repo for maven:

    wget http://repos.fedorapeople.org/repos/dchen/apache-maven/epel-apache-maven.repo -O /etc/yum.repos.d/epel-apache-maven.repo

Fix the release value:

    sed -i s/\$releasever/6/g /etc/yum.repos.d/epel-apache-maven.repo

Install maven:

    yum install apache-maven

_Note:_ Maven will also install java 1.7 and 1.8 so no need to install them manually before this step!
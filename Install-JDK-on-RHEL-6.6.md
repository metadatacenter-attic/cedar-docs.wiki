After installing Apache Maven, install the 1.8. Java Developer package:

    yum install java-1.8.0-openjdk-devel

Configure java version with the interactive tool _alternatives_. Choose 1.8 for each of the below commands:

    alternatives --config java
    alternatives --config javac
    alternatives --config jre_openjdk
    alternatives --config java_sdk_openjdk

Verify java version:

    java -version

Set JAVA_HOME be adding new global profile script:

    vi /etc/profile.d/java.sh

Paste the following content into the file:

    export JAVA_HOME=/usr/lib/jvm/java

Apply the modification for the current shell session:

    source /etc/profile.d/java.sh

Check if JAVA_HOME is set:

    env | grep JAVA_HOME

Verify if Maven is using the correct java version:

    mvn -version

The following are a few ```rpm``` examples that can be used to check installed packages:

    rpm -qa | grep java
    rpm -ql java-1.8.0-openjdk
    rpm -qf /path/to/file
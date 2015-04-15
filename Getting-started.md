[Spark configuration](spark-configuration)

# Getting started

## Download Java, Scala and SBT version

Please note that we're using latest version of this tools. In particular:
- Oracle JDK 1.8.0_40,
- Scala 2.11.6,
- SBT 0.13.8

This article may help you install JDK on Fedora: http://www.if-not-true-then-false.com/2010/install-sun-oracle-java-jdk-jre-7-on-fedora-centos-red-hat-rhel/

Therefore we work on bleeding edge technologies please make sure you're working with the latest Scala. In any problems with packages, remove Scala packages from your system and use it directly from archive (with previously binded proper paths).

To install latest version of SBT on Fedora you can use following commands:
```bash
curl https://bintray.com/sbt/rpm/rpm | sudo tee /etc/yum.repos.d/bintray-sbt-rpm.repo
sudo yum install sbt
```

## Build project

```bash
git clone https://github.com/killrweather/killrweather.git
cd killrweather
cd killrweather
sbt compile
# For IntelliJ users, this creates Intellij project files, but as of
# version 14x you should not need this, just import a new sbt project.
sbt gen-idea
```
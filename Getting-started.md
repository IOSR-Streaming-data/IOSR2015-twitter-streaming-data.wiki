# Getting started

## Spark configuration

[Spark configuration](spark-configuration)

## Download Java, Scala and SBT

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

## Configuring Cassandra

1. [Download the latest Cassandra](http://cassandra.apache.org/download/) and open the compressed file.

2. Start Cassandra - you may need to prepend with sudo, or chown /var/lib/cassandra. On the command line:

```bash
./apache-cassandra-{version}/bin/cassandra -f
```

## Configuring Spark on localhost
Edit `/path/to/spark/conf/slaves` file and put there following content:
```text
localhost
```

Edit `/path/to/spark/conf/spark-env.sh` file and put there following content:
```bash
export SPARK_WORKER_INSTANCES=2
```

Run following commands:
```bash
/path/to/spark/sbin/start-master.sh
/path/to/spark/sbin/start-slaves.sh
```

## Build and run project

```bash
git clone https://github.com/IOSR-Streaming-data/IOSR2015-twitter-streaming-data.git
cd IOSR2015-twitter-streaming-data
sbt assembly
/path/to/spark/bin/spark-submit --class pl.edu.agh.iosr.iosr2015.data.streaming.twitter.Main --master spark://localhost:7077 target/scala-2.10/IOSR-streaming-data-0.1.0.jar <consumer key> <consumer secret> <access token> <access token secret> [<filters>]
```

Please configure your application in Twitter and get `consumer key`, `consumer secret`, `access token`, `access token secret`.
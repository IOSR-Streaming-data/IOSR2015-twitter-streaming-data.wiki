All operations on clusters can be done remotely. Each user that wants to change cluster configuration or deploy an application has to posses private key file (IOSR.pem) for authentication purposses.

## Cluster startup
Currently spark resides on Amazon EC2. It is composed of 5 t2.micro instances (1 master and 4 slaves) in Frankfurt data center. All hosts are grouped into iosr-master and iosr-slaves security groups.
Cluster startup command:
> ./spark-ec2 --key-pair=IOSR --identity-file=/opt/spark/IOSR.pem --instance-type=t2.micro -s 4 --region=us-west-2 launch iosr

## Application deployment
0. Prerequisities:
 - installed scala and sbt
 - registered application on dev.twitter.com

In order to deploy application, one must:
1. In project root, assemble one jar with all dependencies
`sbt assembly`
2. `sbt assembly` creates single jar with all dependencies included in `/core/target` directory
2. Use `spark-submit` script (provided with Spark distribution) to deploy assembled jar:

> cd /spark/root/dir/

> SPARK_MASTER_IP=spark_master_ip bash -c './bin/spark-submit --deploy-mode cluster --class pl.edu.agh.iosr.iosr2015.data.streaming.twitter.Main path/to/core-assembly-0.1.0.jar consumer_key consumer_secret access_token access_token-secret'`

Where: 
spark_master_ip - IP address of Spark Master node e.g 12.34.56.78
consumer_key consumer_secret access_token access_token_secret - values obtained from registered twitter application
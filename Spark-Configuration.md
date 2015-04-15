All operations on clusters can be done remotely. Each user that wants to change cluster configuration or deploy an application has to posses private key file (IOSR.pem) for authentication purposses.

## Cluster startup
Currently spark resides on Amazon EC2. It is composed of 5 t2.micro instances (1 master and 4 slaves) in Frankfurt data center. All hosts are grouped into iosr-master and iosr-slaves security groups.
Cluster startup command:
> ./spark-ec2 --key-pair=IOSR --identity-file=/opt/spark/IOSR.pem --instance-type=t2.micro -s 4 --region=us-west-2 launch iosr

## Application deployment
In order to deploy application ssh into cluster: 
> /spark-ec2 --key-pair=IOSR --identity-file=/opt/spark/IOSR.pem login iosr
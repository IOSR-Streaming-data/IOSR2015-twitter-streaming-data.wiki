## Cluster startup
Currently spark resides on Amazon EC2. It is composed of 5 t2.micro instances (1 master and 4 slaves) in Frankfurt data center. All hosts are grouped into iosr-master and iosr-slaves security groups.
Cluster startup command:
> ./spark-ec2 --key-pair=iosr-eu-central-1 --identity-file=/opt/spark/iosr-eu-central-1.pem --instance-type=t2.micro -s 4 --region=eu-central-1 launch iosr

## Application deployment
In order to deploy application ssh into cluster: 
> /spark-ec2 --key-pair=iosr-eu-central-1 --identity-file=/opt/spark/iosr-eu-central-1.pem login iosr
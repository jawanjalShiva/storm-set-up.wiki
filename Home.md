Welcome to the storm-set-up wiki!

Start from [https://storm.apache.org/documentation/Home.html](https://storm.apache.org/documentation/Home.html)
Understand Rationale: Go to [https://storm.apache.org/documentation/Rationale.html](https://storm.apache.org/documentation/Rationale.html) 
Proceed for hands on: Go to [https://storm.apache.org/documentation/Tutorial.html](https://storm.apache.org/documentation/Tutorial.html)
There are two kinds of nodes on a Storm cluster: **the master node** and **the worker nodes**.

The master node runs a daemon called "Nimbus". Nimbus is responsible for distributing code around the cluster, assigning tasks to machines, and monitoring for failures.
Each worker node runs a daemon called the "Supervisor". The supervisor listens for work assigned to its machine and starts and stop worker processes as necessary based on what Nimbus has assigned to it. 
All coordination between Nimbus and the Supervisors is done through a Zookeeper / Zookeeper cluster.


We are going to install Apache Storm for PROD environment in non-embedded mode on **AWS EC2 Amazon Linux**

I have used Michael Noll's blog as reference [http://www.michael-noll.com/tutorials/running-multi-node-storm-cluster/ ](http://www.michael-noll.com/tutorials/running-multi-node-storm-cluster/ ) 

**Steps for Setting up a Storm cluster: **
•	Set up a Zookeeper cluster
•	Install dependencies on Nimbus and worker machines
•	Download and extract a Storm release to Nimbus and worker machines
•	Fill in mandatory configurations into storm.yaml
•	Launch daemons under supervision using "storm" script and a supervisor of your choice


**                    Install JAVA 8**

Use the following commands to install ORACLE JAVA 8. JAVA 7 will not work & will throw error at last stage i.e. while making deployment

`$ cd /tmp/`
`$ wget https://s3-us-west-1.amazonaws.com/filesandy/jdk-8u31-linux-x64.rpm`
`$ rpm -ivh jdk-8u31-linux-x64.rpm`
`$ ls -lhtr /usr/java/jdk1.8.0_31/jre/bin/java`
`$ sudo alternatives --install /usr/bin/java java /usr/java/jdk1.8.0_31/jre/bin/java 200000`
`$ set JAVA_HOME=/usr/java/latest`
`$ sudo alternatives --config java`
`$ java  -version`

`After installing JAVA 8, if you have done node-to-node, Client-to-node encryption ; you need to replace `
`local_policy.jar  US_export_policy.jar from another JAR files for JCE library updatation purpose.  Replace both of the JARs from /usr/java/latest/jre/lib/security/`

ZooKeeper
``http://zookeeper.apache.org/doc/r3.3.3/zookeeperAdmin.html ``
Steps:
1. Install the Java JDK

`wget https://s3-us-west-1.amazonaws.com/filesandy/jdk-8u31-linux-x64.rpm`
`yum install jdk-8u31-linux-x64.rpm`
`export JAVA_HOME=/usr/java/jdk1.8.0_31`

2. Set the Java heap size. This is very important to avoid swapping, which will seriously degrade ZooKeeper performance. Be conservative - use a maximum heap size of 3GB for a 4GB machine.

Get latest Stable version of Zookeeper
Get Zookepr tar.gz file. Unpack it in /var/lib . Change name of folder from zookeeper-3.4.6 to zookeeper . Path should be /var/lib/zookeeper

$`wget http://mirror.nexcess.net/apache/zookeeper/zookeeper-3.4.6/zookeeper-3.4.6.tar.gz `
$`tar -zvxf zookeeper-3.4.6.tar.gz`
$`rm -rf zookeeper-3.4.6.tar.gz`
$`cd zookeeper-3.4.6/`



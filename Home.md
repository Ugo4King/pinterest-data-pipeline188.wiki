**Step-by-Step Setup:**
1.  Provision Amazon MSK cluster through the AWS Management Console.
2.  Configure your MSK cluster settings, including the number of brokers, instance types, security settings, etc.
3.  Create topics within your MSK cluster to organize incoming data.
4.  Update Kafka configurations in your application code to connect to the provisioned MSK cluster.


**Provision Amazon MSK Cluster:**

1. Navigate to the AWS Management Console and search for "MSK".
2. Click on "Create cluster" and follow the setup wizard.
3. Choose a suitable deployment mode (Single-broker, Multi-broker, or Dedicated Zookeeper).
4. Configure your cluster settings, including the number of brokers, instance types, security settings, etc.
5. Review and confirm your settings, then create the cluster.

**Create Kafka Topics:**

Once the cluster is provisioned, 
1. Navigate to the Amazon MSK console.
2. Select your cluster and navigate to the "Kafka settings" tab.
3. Click on "Create topic" and specify the topic name, number of partitions, replication factor, etc.
4. Create topics as needed to organize incoming data.

**Update Kafka Configurations:**

Update Kafka configurations in your application code to connect to the provisioned MSK cluster.
Configure producers to write data to the specified topics and consumers to read data from these topics.


Amazon EC2 
***Launch EC2 Instance:***

1. Navigate to the AWS Management Console and search for "EC2".
2. Click on "Launch Instance" and choose an Amazon Machine Image (AMI) suitable for your requirements.
3. Select an instance type, configure instance details, add storage, configure security groups, etc.
4. Review and launch the instance.
(**NB:** for the purpose of this project we are using already provisioned EC2 so we only SSH into it)

**Connecting to Ec2 using SSH**
1. create a `.pam` file in your local directory that will contain the key pair for the instance you are lunching.
2. Set the neccessary permission by running the following code on your localhost terminal `chmod 400 /path/to/private_key.pem.`
3. navigate to the directory with the `.pam` file and run the SSH code `ssh -i "private_key.pem" ec2-user@public_dns_name.` or run it in any directory by providing the right path to th`.pam` file `ssh -i /path/to/private_key.pem ec2-user@public_dns_name.`

**Install Kafka Client:**

1. SSH into the EC2 instance using your preferred SSH client.
2. Install Kafka client dependencies using package managers like apt or yum. (i.e install java-1.8.0 using `sudo yum install java-1.8.0`)
3. Download Apache Kafka using the following `wget https://archive.apache.org/dist/kafka/2.8.1/kafka_2.12-2.8.1.tgz` and extract the zipped file using `tar -xzf kafka_2.12-2.8.1.tgz`.
4. Configure your Kafka client to use AWS IAM authentication to the cluster, by adjusting server.properties file. firstly navigate to the kafka intalled directory and cd into the lib folder and download the **IAM MSK authentication package** by running the following command `
wget https://github.com/aws/aws-msk-iam-auth/releases/download/v1.1.5/aws-msk-iam-auth-1.1.5-all.jar`. 
5. set up the class path environment by running the following command `export CLASSPATH=/home/ec2-user/kafka_2.12-2.8.1/libs/aws-msk-iam-auth-1.1.5-all.jar`


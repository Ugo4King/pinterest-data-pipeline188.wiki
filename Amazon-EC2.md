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
3. Download Apache Kafka using the following ```sh
`wget https://archive.apache.org/dist/kafka/2.8.1/kafka_2.12-2.8.1.tgz`
 
and extract the zipped file using 
`tar -xzf kafka_2.12-2.8.1.tgz`
```
4. Configure your Kafka client to use AWS IAM authentication to the cluster, by adjusting server.properties file. firstly navigate to the kafka intalled directory and cd into the lib folder and download the **IAM MSK authentication package** by running the following command `
wget https://github.com/aws/aws-msk-iam-auth/releases/download/v1.1.5/aws-msk-iam-auth-1.1.5-all.jar`. 
5. set up the class path environment by running the following command `export CLASSPATH=/home/ec2-user/kafka_2.12-2.8.1/libs/aws-msk-iam-auth-1.1.5-all.jar`


***Configure Kafka client to use AWS IAM***
1. Navigate to kafka installation folder and cd into bin and run the following command `nano clinent.properties`
2. Ensure that it contains
```sh
# Sets up TLS for encryption and SASL for authN.
security.protocol = SASL_SSL

# Identifies the SASL mechanism to use.
sasl.mechanism = AWS_MSK_IAM

# Binds SASL client implementation.
sasl.jaas.config = software.amazon.msk.auth.iam.IAMLoginModule required awsRoleArn="Your Access Role";

# Encapsulates constructing a SigV4 signature based on extracted credentials.
# The SASL client bound by "sasl.jaas.config" invokes this class.
sasl.client.callback.handler.class = software.amazon.msk.auth.iam.IAMClientCallbackHandler

# Additional line of configuration
# Specify the AWS region for the MSK cluster
bootstrap.servers = your-broker-hostname.amazonaws.com:9094
sasl.region = us-east-1
```
***Connect to Kafka Cluster:***

1. Connect to the Kafka cluster using the bootstrap servers provided in the Amazon MSK console. 
2. Create a kafka topic by running the following command 
```sh
./kafka-topics.sh --bootstrap-server BootstrapServerString --command-config client.properties --create --topic <topic_name>
``` 
eunsuer you are in kafka/bin directory before running the code. also change the bootstrap-server and kafka topic.
3. Create and Runn a producer by running the following command 
```sh
./kafka-console-producer.sh --bootstrap-server BootstrapServerString --producer.config client.properties --group students --topic <topic_name>
```
4. Create and run consumer by running the following command 
```sh
./kafka-console-consumer.sh --bootstrap-server BootstrapServerString --consumer.config client.properties --group students --topic <topic_name> --from-beginning
```

# ECS Logging with Fluent Bit

Fluent Bit is an open source and multi-platform Log Processor and Forwarder which allows you to collect data/logs from different sources, unify and send them to multiple destinations

![](https://d2908q01vomqb2.cloudfront.net/ca3512f4dfa95a03169c5a670a4c91a19b3077b4/2019/07/09/log-routing-concept-1024x323.png)

We are using fluent bit for streaming logs from our ECS Cluster to ElasticSearch. 

## Workflow
* Add the following user data to ECS container instances 
``` 
#!/bin/bash
echo "ECS_AVAILABLE_LOGGING_DRIVERS=[\"awslogs\",\"fluentd\"]" >> /etc/ecs/ecs.config 
```
* Build a docker image containing fluent-bit configuration    
###  Dockerfile
```
FROM amazon/aws-for-fluent-bit:1.2.0
ADD fluent-bit.conf /fluent-bit/etc/
```
### fluent-bit.conf
```
[SERVICE]
    Flush        5
    Daemon       Off
    Log_Level    debug

[INPUT]
    Name forward
    unix_path /var/run/fluent.sock

[OUTPUT]
    Name  es
    Match *
    Host elasticsearch.dev.binaryfountain.com
    Port 80
    Index fluentbit
    Type  docker
```
We are giving the URL of ElasticSearch in above config file and specifying the Index
* Build the container image and push to ECR repository
```
$ docker build --tag fluent-bit:0.1 .
$ ecs-cli push fluent-bit:0.1
``` 
* Now we need to create a fluent-bit daemon service in our ECS cluster using the above container image.
```
$ aws cloudformation deploy \
      --template-file ecs-fluent-bit-daemonset.yml \
      --stack-name ecs-fluent-bit-daemon-service \
      --parameter-overrides \
      EnvironmentName=fluentbit-daemon-service \
      DockerImage=XXXXXXXXXXXX.dkr.ecr.us-west-2.amazonaws.com/fluent-bit:0.1 \
      Cluster=<cluster name> \
      --region <region> \
      --capabilities CAPABILITY_NAMED_IAM
```
[ecs-fluent-bit-daemonset.yml](https://raw.githubusercontent.com/rioseo/devops-wiki/master/fluentbit/ecs-fluent-bit-daemonset.yml)
* This will create a daemon task in all container instances.
* Now we can specify the log driver option in our container task definition    
For example 
```
{
	"requiresCompatibilities": [
		"EC2"
	],
	"containerDefinitions": [{
		"name": "nginx-fluentbitdemo",
		"image": "nginx:1.17",
		"memory": 100,
		"essential": true,
		"portMappings": [{
			"hostPort": 80,
			"protocol": "tcp",
			"containerPort": 80
		}],
		"logConfiguration": {
			"logDriver": "fluentd",
			"options": {
				"fluentd-address": "unix:///var/run/fluent.sock",
				"tag": "logs-from-nginx"
			}
		}
	}],
	"family": "nginx-fluentbitdemo"
}



```
* In above task definition we are specifying the log driver as **fluentd** and fluent-address as **unix:///var/run/fluent.sock**
* If we need to stream custom log files using fluent-bit then we need to create symlinks to STDOUT pipe. We can accomplish this task using our container docker file.    
For example
```
RUN ln -sf /proc/1/fd/1 /var/log/apache2/access.log
RUN ln -sf /proc/1/fd/1 /var/log/custom/custom.log
```
Note : Need to run above lines before restarting the services. 

## URLs of ElasticSearch and Kibana ( ECS DEV Cluster )
* Kibana - https://kibana.dev.binaryfountain.com/app/kibana#/discover?_g=()
* Live Log trail - https://kibana.dev.binaryfountain.com/app/logtrail
* ElasticSearch - http://elasticsearch.dev.binaryfountain.com/
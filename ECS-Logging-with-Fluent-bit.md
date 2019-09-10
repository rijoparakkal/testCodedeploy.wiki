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
# ECS Logging with Fluent Bit

Fluent Bit is an open source and multi-platform Log Processor and Forwarder which allows you to collect data/logs from different sources, unify and send them to multiple destinations

![](https://d2908q01vomqb2.cloudfront.net/ca3512f4dfa95a03169c5a670a4c91a19b3077b4/2019/07/09/log-routing-concept-1024x323.png)

We are using fluent bit for streaming logs from our ECS Cluster to ElasticSearch. 

## Workflow
* Create the td-agent-bit.conf(Fluentbit config file) as follows 
```
[SERVICE]
    # Flush
    # =====
    # Set an interval of seconds before to flush records to a destination
    #Flush        8

    # Daemon
    # ======
    # Instruct Fluent Bit to run in foreground or background mode.
    Daemon       On

    # Log_Level
    # =========
    # Set the verbosity level of the service, values can be:
    #
    # - error
    # - warning
    # - info
    # - debug
    # - trace
    #
    # By default 'info' is set, that means it includes 'error' and 'warning'.
    Log_Level    debug

    # Parsers_File
    # ============
    # Specify an optional 'Parsers' configuration file
    Parsers_File parsers.conf
    Plugins_File plugins.conf

    # HTTP Server
    # ===========
    # Enable/Disable the built-in HTTP Server for metrics
    HTTP_Server  Off
    HTTP_Listen  0.0.0.0
    HTTP_Port    2020

[INPUT]
    Name tail
    tag tomcat
    path /var/log/binaryfountain/user-api/user-api.log
    Multiline On
    Multiline_Flush 5
    Parser_Firstline Start
    Parser_1 Entire
    Path_Key file

[FILTER]
    Name record_modifier
    Match *
    Record container_name @DOCKER_ENV@-user-api

[OUTPUT]
    Name  es
    Host  elasticsearch.dev.binaryfountain.com
    Port  80
    Index fluentbit


```
## Notes
* We mentioned our log file path as ` path /var/log/binaryfountain/user-api/user-api.log `     
* We mentioned output as Elastic Search URL ` Host  elasticsearch.dev.binaryfountain.com `
* We are using parsers.conf for parsing our multiline exceptions with the help of regex

` parsers.conf `

```
[PARSER]
    Name        Start
    Format      regex
    Regex       ^(?<time>(\d)+(-\S+)+(\S)+\W(\S)+)(\s+)(?<action>\S+)(\s+)(?<on>\S+)(\s+)(?<log>.*)
    #Time_Key    time
    #Time_Format %Y-%m-%d %H:%M:%S.%L
    #Time_Keep On

[PARSER]
    Name        Entire
    Format      regex
    Regex       (?m-ix)^(?<time>(\d)+(-\S+)+(\S)+\W(\S)+)(\s+)(?<action>\S+)(\s+)(?<on>\S+)(\s+)(?<log>.*)
    #Time_Key    time
    #Time_Format %Y-%m-%d %H:%M:%S.%L
    #Time_Keep On


``` 

## Notes


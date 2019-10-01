# ECS Logging with Fluent Bit

Fluent Bit is an open source and multi-platform Log Processor and Forwarder which allows you to collect data/logs from different sources, unify and send them to multiple destinations

![](https://d2908q01vomqb2.cloudfront.net/ca3512f4dfa95a03169c5a670a4c91a19b3077b4/2019/07/09/log-routing-concept-1024x323.png)

We are using fluent bit for streaming logs from our ECS Cluster to ElasticSearch. 

## Workflow
## Configuration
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
### Notes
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

### Notes

* Parser Start is the regex matching the log entries without the multiline exceptions.
* Parser Entire is the regex matching all the log entries including multiline exceptions.

## Add the fluent bit installation commands to our docker file

```
RUN /usr/bin/wget -qO - http://packages.fluentbit.io/fluentbit.key | apt-key add -
RUN echo "deb http://packages.fluentbit.io/ubuntu xenial main" >> /etc/apt/sources.list
RUN apt-get update && apt-get install -y --no-install-recommends td-agent-bit
COPY td-agent-bit.conf /etc/td-agent-bit/
COPY parsers.conf /etc/td-agent-bit/
```

## Add the start script in our start_bf.sh

`/opt/td-agent-bit/bin/td-agent-bit -c /etc/td-agent-bit/td-agent-bit.conf `    
Now the agent will start pushing the logs to Elastic Search.


## Kibana and Log trail installation

` Dockerfile `
```
FROM kibana:7.3.2
RUN ./bin/kibana-plugin install https://github.com/sivasamyk/logtrail/releases/download/v0.1.31/logtrail-7.3.2-0.1.31.zip
COPY logtrail.json /usr/share/kibana/plugins/logtrail/logtrail.json
```

` logtrail.json `

```
{
  "version" : 2,
  "index_patterns" : [
    {
      "es": {
        "default_index": "fluentbit*"
      },
      "tail_interval_in_seconds": 10,
      "es_index_time_offset_in_seconds": 0,
      "display_timezone": "local",
      "display_timestamp_format": "MMM DD HH:mm:ss",
      "max_buckets": 500,
      "default_time_range_in_days" : 0,
      "max_hosts": 100,
      "max_events_to_keep_in_viewer": 5000,
      "default_search": "",
      "fields" : {
        "mapping" : {
            "timestamp" : "@timestamp",
            "hostname" : "container_name",
            "message": "log"
        }

      }

    }
  ]
}
```

### Note
* Here we mentioned the ES index and mapping fields which we need to display in log tail. We selected the timestamp,container_name and log fields.

## URLs of ElasticSearch and Kibana ( ECS DEV Cluster )
* Kibana - https://kibana.dev.binaryfountain.com/app/kibana#/discover?_g=()
* Live Log trail - https://kibana.dev.binaryfountain.com/app/logtrail
* ElasticSearch - http://elasticsearch.dev.binaryfountain.com/    
### Notes  
* Please connect BF VPN to access above URLs
* Please zoom-out the browser window to see the play/resume button in log trail page if it is not displaying

![](https://raw.githubusercontent.com/rioseo/devops-wiki/rijoparakkal-patch-2/images/logtrail.PNG)
# Elastic Cluster Health Monitoring using Logz.io
* We have created two dashboards in logz.io for monitoring the health of the 2 elastic clusters.
* We have enabled the alerts in pagerduty and slack channel for monitoring the cluster .
## Parameters in dashboard
* Number of nodes
* ES Cluster status
* Number of data nodes
* Heap used
* Number of pending tasks
* Active shards
* Name of the active nodes
## Alert conditions
* Docker containers are using for the data collection. If the data is not coming to logz.io from the node which we mentioned in container configuration for a 30 minutes period then the alert will trigger with critical severity. 
## Dashboard URLs
* RSA Local Reporting Cluster - https://app.logz.io/#/goto/4b020ca32dff71a0bd2565d97a24d4d7?switchToAccountId=61652
* RLS Change/Feed Log Cluster - https://app.logz.io/#/goto/8333b42835c8f987720316aee0f9ad2e?switchToAccountId=61652


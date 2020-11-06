# Login
Access to grafana [uncode.unal.edu.co/monitor](uncode.unal.edu.co/monitor) and login with the user and password.  
![Grafana Login](assets/monitoring/grafana-login.png)  
# UNCode Dashboard
It is the default dashboard, therefore it is the first page you see after the login. It has the following sections:  
![UNCode Dashboard Sections](assets/monitoring/grafana-uncode-sections.png)  
## General
This sections contains the general information about the health of the server  
![General Section](assets/monitoring/grafana-general-section.png)  
## Docker Containers
This sections contains the information about the running, paused and stopped containers, data of the containers that should be running all the time and the containers that have been created by each of the types.  
![Docker Containers Section](assets/monitoring/grafana-dockerC-section.png)  
## Docker Resources
This sections contains the information about CPU and Memory used by each container.  
![Docker Resources Section](assets/monitoring/grafana-dockerR-section.png)  
## Server Resources
This sections contains the information about CPU, Memory and SWAP used by the server.  
![Server Resources Section](assets/monitoring/grafana-server-section.png)  
## Filesystems
This sections contains the information about the space used by all the filesystems.  
![Filesystem Section](assets/monitoring/grafana-filesystem-section.png)  
## Services
This sections contains the information about all services that should be running.  
![Services Section](assets/monitoring/grafana-services-section.png)  

# Create new panel
To create a new panel you need to add the Prometheus query that you want to show.  
For example:  
![New Panel](assets/monitoring/grafana-newpanel.png)  

# Alerts
## Create Notification Channel
To create a new notification channel you need to access through the left navigation bar.  
![Notification Channel](assets/monitoring/grafana-notification.png)  
### Email
To add a new list of emails you need to fill the required fields.  
![Email Channel](assets/monitoring/grafana-email.png)  
### Slack
Follow the instructions available in [Grafana Documentation](https://grafana.com/docs/grafana/latest/alerting/notifications/#slack).
## Create an alert
In a panel, it can be create an alert over any Prometheus query. In the edit panel section the rules, conditions and notifications can be set. For example:  
![Alerts](assets/monitoring/grafana-alert.png)  
## (Trick) Send daily reports in the Open Source Version
The enterprise version allow to send reports, but this is not possible in the Open Source Version. To have a daily graph report, you can follow the next steps.  
1. Add a query to the panel you want to send daily with the query shown in the image and disabled it.  
![Time Query](assets/monitoring/grafana-query-time.png)  
2. Add an alert of this metric.  
![Daily Alert](assets/monitoring/grafana-daily-alert.png)  
In this case, an alert is send at 7:00AM. The query returns values between 0 and 2400. Each 100 is an hour, for example, the value 500 is 5:00AM, and 1700 is 5:00PM. Other date times can be calculated, like 950 is 9:30AM and so on.
## Known issues
Some times the default graph is send when an alert is generated. The images looks like:  
![Default Image](assets/monitoring/grafana-default-image.png)  
The grafana log shows an error like:
```
Nov 05 06:52:10 viota.unal.edu.co grafana-server[27983]: t=2020-11-05T06:52:10-0500 lvl=dbug msg="Calling renderer plugin" logger=rendering renderer=plugin req="url:\"http://localhost:9091/monitor/d-solo/F3OFiqOGk/daily-report-uncode?orgId=1&panelId=6&render=1\" width:1000 height:500 deviceScaleFactor:1 filePath:\"/datos/monitor/grafana/png/JB4rcgxr56aVxeXvsIJR.png\" renderKey:\"V2HY7BVL56IFvr2UddTqJ7SHyX9Tt9rD\" domain:\"localhost\" timeout:15 "
```
***This issue is under review***

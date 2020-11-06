# Grafana 
Check if the grafana-server service is running. Access through localhost:9091 or uncode.unal.edu.co/monitor
# Prometheus
Check if the prometheus service is running. Start it if not.
Access to localhost:9090/targets and check if all targets are up.
# Node Exporter
Check if the node_exporter service is running. Start it if not.
To check that Node Exporter is running, execute:
```
curl localhost:9100/metrics
```
# cAdvisor
This is a docker container. If it is not running, `/usr/bin/uncode_cadvisor_start` it can be executed.
To check that cAdvisor is running, execute:
```
curl localhost:9101/metrics
```
# Docker Metrics
To check that Docker Metrics is running execute:
```
curl localhost:9102/metrics
```
The output should be something like:
```
# HELP builder_builds_failed_total Number of failed image builds
# TYPE builder_builds_failed_total counter
builder_builds_failed_total{reason="build_canceled"} 0
builder_builds_failed_total{reason="build_target_not_reachable_error"} 0
builder_builds_failed_total{reason="command_not_supported_error"} 0
...
```
In case this is not the output, check /etc/docker/daemon.json  
It should contains:
```
"metrics-addr" : "168.176.239.145:9102",
"experimental" : true
```
Otherwise, add those and restart the docker service.

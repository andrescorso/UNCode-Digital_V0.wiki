To monitor some metrics of the server where UNCode is deployed, it can be installed some tools. Those tools are [Grafana](https://grafana.com/), [Prometheus](https://prometheus.io/), [Node Exporter](https://github.com/prometheus/node_exporter), [cAdvisor](https://github.com/google/cadvisor) and [Docker Metrics](https://docs.docker.com/config/daemon/prometheus/).
## Components
The structure of the components that make possible the monitoring are shown below.  
![Monitor Structure](assets/monitoring/components.png)  
Prometheus collects the data from Node Exporter, cAdvisor and Docker Metrics. Data stored in Prometheus is queried by Grafana to show the information through Dashboards or to send Alerts via [email](https://grafana.com/docs/grafana/latest/alerting/notifications/#email) or via [Slack webhook](https://grafana.com/docs/grafana/latest/alerting/notifications/#slack).
Ports are configurable. 

## Installation 
Here is explained the step by step to install the components to monitor the server. 

### Node Exporter
1. Download and extract the package.  
   ```Shell
   NODE_V="1.0.1"
   wget https://github.com/prometheus/node_exporter/releases/download/v${NODE_V}/node_exporter-${NODE_V}.linux-amd64.tar.gz
   tar -zxvf node_exporter-${NODE_V}.linux-amd64.tar.gz; mv node_exporter-${NODE_V}.linux-amd64 node_exporter
   ```
2. Create the service  
   Create the file `/etc/systemd/system/node_exporter.service` with:
   ```
   [Unit]
   Description=Node Exporter
   Wants=network-online.target
   After=network-online.target

   [Service]
   User=prometheus
   ExecStart=MONITOR_PATH/node_exporter/node_exporter \
          --collector.systemd \
          --collector.filesystem.ignored-mount-points "^/(sys|proc|dev|host|etc|rootfs/var/lib/docker/containers|rootfs/var/lib/docker/overlay2|rootfs/run/docker/netns|rootfs/var/lib/docker/aufs)($$|/)"

   [Install]
   WantedBy=default.target
   ´´´
3. Start and enable the node_exporter service
### cAdvisor
1. Create the file cadvisor/docker-compose.yml
   ```
   cadvisor:
    image: gcr.io/cadvisor/cadvisor:CADVISOR_V
    restart: always
    command: 
      - '--housekeeping_interval=15s'
      - '--docker_only=true'
      - '--disable_metrics=disk,network,tcp,udp,percpu,sched,process'
    ports:
      - 'CADVISOR_PORT:8080'
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:rw
      - /sys:/sys:ro
      - /dev/disk/:/dev/disk:ro
      - /var/lib/docker:/var/lib/docker:ro
   ```
   Replace CADVISOR_V by "v0.35.0", CADVISOR_PORT by the chosen port. Several metrics are disabled because are not needed.
2. Create a script to start cAdvisor
   ```
   #!/bin/bash
   cd MONITOR_PATH/cadvisor
   echo "Starting cadvisor"
   docker-compose up -d 
   if [ $? -eq 0 ];then
     echo "cAdvisor started successfully"
   else
     echo "A problem occured during the start of cAdvisor"
   fi
   ```
3. Start the container using the script.

### Docker Metrics
1. Add this configuration to /etc/docker/daemon.json
   ```
   {
     "metrics-addr" : "168.176.26.80:9102",
     "experimental" : true
   }
   ```
2. Restart Docker service

### Prometheus
1. Download and extract the package
   ```
   PROM_V="2.21.0"
   wget https://github.com/prometheus/prometheus/releases/download/v${PROM_V}/prometheus-${PROM_V}.linux-amd64.tar.gz
   tar -zxvf prometheus-${PROM_V}.linux-amd64.tar.gz; mv prometheus-${PROM_V}.linux-amd64 prometheus
   ```
2. Edit the file 
    ```
    global:
      scrape_interval:     15s # Set the scrape interval to every 15 seconds. Default is every 1 minute.
      evaluation_interval: 15s # Evaluate rules every 15 seconds. The default is every 1 minute.
    scrape_configs:
      - job_name: 'prometheus'
        static_configs:
          - targets: ['localhost:9090']
      - job_name: 'grafana'
        static_configs:
          - targets: ['localhost:GRAFANA_PORT']
    
      - job_name: 'node-exporter' 
        static_configs: 
          - targets: ['SERVER_IP:9100']
      - job_name: 'cadvisor'
        static_configs:
          - targets: ['SERVER_IP:CADVISOR_PORT']
      - job_name: 'docker'
        static_configs:
          - targets: ['SERVER_IP:DMETRICS_PORT']
    ```
    Replace the information with your configuration.
3. Create the service /etc/systemd/system/prometheus.service
    ```
    [Unit]
    Description=Prometheus Server
    Documentation=https://prometheus.io/docs/introduction/overview/
    After=network-online.target

    [Service]
    User=prometheus
    Restart=on-failure

    #Change this line if you download the 
    #Prometheus on different path user
    ExecStart=MONITOR_PATH/prometheus/prometheus \
      --config.file=MONITOR_PATH/prometheus/prometheus.yml \
      --storage.tsdb.path=MONITOR_PATH/prometheus/data

    [Install]
    WantedBy=multi-user.target
    ```
4. Start and enable the service

### Grafana
1. Install Grafana.
    In Centos or Red Hat
    ```
    GRAF_V="7.1.5-1"
    wget https://dl.grafana.com/oss/release/grafana-${GRAF_V}.x86_64.rpm
    yum localinstall grafana-${GRAF_V}.x86_64.rpm
    ```
2. Configure /etc/grafana/grafana.ini
   ```
   [paths]
   # Path to where grafana can store temp files, sessions, and the sqlite3 db (if that is used)
   data = MONITOR_PATH/grafana

   # Directory where grafana will automatically scan and look for plugins
   plugins = MONITOR_PATH/grafana/plugins

   #################################### Server ####################################
   [server]
   # The http port  to use
   http_port = GRAFANA_PORT

   # The public facing domain name used to access grafana from a browser
   domain = GRAFANA_DOMAIN

   # The full public facing url you use in browser, used for redirects and emails
   # If you use reverse proxy and sub path specify full url (with sub path)
   root_url = %(protocol)s://%(domain)s:%(http_port)s/GRAFANA_URL

   # Serve Grafana from subpath specified in `root_url` setting. By default it is set to `false` for compatibility reasons.
   serve_from_sub_path = true

   #################################### SMTP / Emailing ##########################
   [smtp]
   enabled = true
   host = smtp.gmail.com:465
   user = ...
   # If the password contains # or ; you have to wrap it with triple quotes. Ex """#password;"""
   password = ...
   ;cert_file =
   ;key_file =
   skip_verify = true
   from_address = ...
   from_name = UNCode Alert
   ```
   The SMTP is needed if email alerts will be configured. Edit root_url if your using a proxy.
3. Start and enable the grafana-server service.

## Additional Configuration
### Graphs in the alerts
1. Install the image renderer plugin
    ```
    grafana-cli --pluginsDir \"${MONITOR_PATH}/grafana/plugins\" plugins install grafana-image-renderer
    ```
2. Install dependencies  
   Centos - RedHat
   ```
    yum install at-spi2-atk
    yum install libXScrnSaver
    yum install gtk3
   ```
### Dashboards
Two dashboards were build to show relevant information of UNCode ([General Dashboard](assets/monitoring/uncode_dashboard.json) and [Daily Reports Dashboard](assets/monitoring/uncode_reports.json)). They can be imported in Grafana after replace some fields. 
```
sed 's@SERVER_IP@'${SERVER_IP}'@g;s@GRAFANA_PORT@'${GRAFANA_PORT}'@g;s@CADVISOR_PORT@'${CADVISOR_PORT}'@g;s@DMETRICS_PORT@'${DMETRICS_PORT}'@g' ./config_files/uncode_dashboard.json > ${MONITOR_PATH}/uncode_dashboard.json
sed 's@SERVER_IP@'${SERVER_IP}'@g;s@GRAFANA_PORT@'${GRAFANA_PORT}'@g;s@CADVISOR_PORT@'${CADVISOR_PORT}'@g;s@DMETRICS_PORT@'${DMETRICS_PORT}'@g' ./config_files/uncode_reports.json > ${MONITOR_PATH}/uncode_reports.json
```
### Final Configuration
In Grafana Webpage
1. Add prometheus as data source"
2. Add dashboards Ex. 1860 or 10566
3. Add notification channels (To send alerts)

## Script to install all shown above
To make the installation process easy, the [monitoring.tar.gz](assets/monitoring/monitoring.tar.gz) package is provided. It contains the needed files to download and install all the software required.  
The package contains:  
```
monitoring
├── cadvisor
│   ├── docker-compose.yml
│   └── uncode_cadvisor_start
├── config_files
│   ├── daemon.json
│   ├── grafana.ini
│   ├── node_exporter.service
│   ├── prometheus.service
│   ├── prometheus.yml
│   ├── uncode_dashboard.json
│   └── uncode_reports.json
└── install_monitoring.sh
```
The shell script contains all the instructions to install and configure the monitoring environment. Some variables can be edited. 
```
###### CONFIG ######
SERVER_IP="X.X.X.X"
MONITOR_PATH="/opt/monitor"

GRAFANA_PORT="9091"
GRAFANA_DOMAIN="myuncode.com"
GRAFANA_URL="monitor"

CADVISOR_PORT="9101"
DMETRICS_PORT="9102"

PROM_V="2.21.0"
NODE_V="1.0.1"
GRAF_V="7.1.5-1"
CADVISOR_V="v0.35.0"
```


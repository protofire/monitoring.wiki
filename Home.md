- [Protofire monitoring solution](#protofire-monitoring-solution)
    - [Key concepts](#key-concepts)
    - [Meter passport relayer project](#meter-passport-relayer-project)
        - [Description](#description)
        - [Key metrics](#key-metrics)
        - [Monitoring implementation](#monitoring-implementation)
    - [Avalanche-Ethereum Bridge project](#avalanche-ethereum-bridge-project)
        - [Description](#description-1)
        - [Key metrics](#key-metrics-1)
        - [Monitoring implementation](#monitoring-implementation-1)
    - [Secret Network project](#secret-network-project)
        - [Description](#description-2)
        - [Key metrics](#key-metrics-2)
        - [Monitoring implementation](#monitoring-implementation-2)
    - [xDAI-Ethereum Bridge project](#xdai-ethereum-bridge-project)
        - [Description](#description-3)
        - [Key metrics](#key-metrics-3)
        - [Monitoring implementation](#monitoring-implementation-3)
- [Armanino monitoring solution](#armanino-monitoring-solution)
    - [Key concepts](#key-concepts)
    - [Key data](#key-data)
    - [Bitcoin node](#bitcoin-node)
        - [Monitoring implementation](#monitoring-implementation)
        - [Logging implementation](#logging-implementation)
    - [Ethereum node](#ethereum-node)
        - [Monitoring implementation](#monitoring-implementation-1)
        - [Logging implementation](#logging-implementation-1)
    - [Ethereum 2 node](#ethereum-2-node)
        - [Monitoring implementation](#monitoring-implementation-2)
        - [Logging implementation](#logging-implementation-2)
    - [Binance Chain node](#binance-chain-node)
        - [Monitoring implementation](#monitoring-implementation-3)
        - [Logging implementation](#logging-implementation-3)
    - [Chainlink node](#chainlink-node)
        - [Monitoring implementation](#monitoring-implementation-4)
        - [Logging implementation](#logging-implementation-4)
    - [Avalanche node](#avalanche-node)
        - [Monitoring implementation](#monitoring-implementation-5)
        - [Logging implementation](#logging-implementation-5)
    - [Tron node](#tron-node)
        - [Monitoring implementation](#monitoring-implementation-6)
        - [Logging implementation](#logging-implementation-6)
- [Filecoin monitoring solution](#filecoin-monitoring-solution)

# Protofire monitoring solution
## Key concepts

For Protofire infrastructure it became obvious that using cloud-native monitoring tools is pointless when it comes to cross-cloud workload - it is more expensive, difficult to manage and poorly documented solution, and it also becomes as decentralized as the blockchain nodes themselves, while logging and monitoring systems should remain centralized to simplify the management of “digital forest” you own.
 
Since every covered blockchain has its own way of displaying the required metrics (such as block number, etc.) we need a transformation tool that can ingest from many different sources and standardize the output. Taking into account all the requirements above we decided to use the following stack of tools: Telegraf agent as a metrics gathering tool, InfluxDB as a storage for time-series data and Grafana as a visualization and alerting tool. This combination of tools allowed our solution to be cloud-agnostic and pretty simple in terms of configuration.

For now we have four projects fully covered by our monitoring solution.

The easiest way to start building the same monitoring solution is to download the latest version of [Grafana](https://grafana.com/grafana/download) and [InfluxDB](https://portal.influxdata.com/downloads).

The requirements for our database was to handle less 750,000 field writes per second and less than 100 moderate queries per second. According to [hardware sizing guidelines](https://docs.influxdata.com/influxdb/v1.8/guides/hardware_sizing/) we decided to go with a single node option. It was installed on CentOS 7 virtual instance with 2 vCPU, 8GB RAM, 40GB Disk. Taking into account that our database wouldn’t be heavily loaded we decided to install Grafana on the same instance.

After the InfluxDB installation we decided to create several database users. One user for telegraf agents with `WRITE` privileges on the main database and another one for the Grafana process with `READ` privileges. InfluxDB provides the CLI tool named `influx` for interacting with an InfluxDB server. Influx command is like the `mysql` on MySQL, and `mongo` on the MongoDB database. To interact with InfluxDB server use the CLI with the command provided below:

```bash
influx
```

Now you are connected to the default influxdb server on port `8086`. To create a new database and both `telegraf` and `grafana` users with some passwords like `STRONG_PASSWORD` the following influxdb queries can be used:

```bash
CREATE DATABASE telegraf
CREATE USER telegraf WITH PASSWORD 'STRONG_PASSWORD'
CREATE USER grafana WITH PASSWORD ‘ANOTHER_STRONG_PASSWORD’
GRANT WRITE ON “telegraf” TO “telegraf”
GRANT READ ON “telegraf” TO “grafana”
```

More information around InfluxDB authorization can be found [here](https://docs.influxdata.com/influxdb/v1.8/administration/authentication_and_authorization/).

Telegraf configuration was a bit complex. After investigations we ended up with two configuration files. One is generic and is used to gather common system metrics such as CPU, Memory and Disk Space utilization, and the additional one is more blockchain-specific. 
Once you download and install Telegraf from the [Influx website](https://portal.influxdata.com/downloads/) you will see a default configuration file in `/etc/telegraf/telegraf.conf`. Despite the fact you can start using the default configuration, you finally will end up having a huge amount of not so useful metrics pushed to your database. To cut down metrics count we decided to replace the default `/etc/telegraf/telegraf.conf` file with our custom one. Get the custom file by running:

```bash
sudo wget -O /etc/telegraf/telegraf.conf https://raw.githubusercontent.com/protofire/monitoring/main/telegraf/telegraf.conf
```

The basic configuration file also contains InfluxDB database credentials. So if you are using our one do not forget to open it with your favorite text editor and replace the database credentials with your own you have created previously (you will need a user with WRITE privileges here)

After these steps you’ll be gathering system metrics, but not the blockchain-specific ones. In the article sections below you will find code examples for each particular Blockchain project we are working on. Unless stated otherwise you should put these configuration files in `telegraf/telegraf.d/` directory. Also you will find the open-sourced Grafana dashboards that you can reuse. It is highly recommended to leave the `hostname` parameters in Telegraf configuration files as is because provided Grafana dashboards depend on these tags. After putting new configuration files do not forget to restart Telegraf to apply all the changes in configuration files

## Meter passport relayer project
### Description

Meter Passport is essentially an implementation of ChainSafe Chainbridge which allows transferring ERC20 tokens between networks. Protofire participates in Meter Passport as a relayer - basically an oracle that monitors transfer events on all the preconfigured networks (currently - Meter, ETH and Binance Smart Chain) and approves the assets transfer accordingly. Also Protofire runs its own validator node on the Meter network

For this project we deployed two MS Azure virtual machines. First is a Meter blockchain node, second is an oracle that is watching the bridge transfer events. As for the Ethereum and BSC nodes it was decided to reuse nodes from other projects. To simplify the onboarding process we decided to write and open source an [Ansible role](https://github.com/protofire/meter-passport-playbooks). You can use that role to quickly deploy the infrastructure set on your own virtual machines.

### Key metrics

From the node and the relayer instances we are gathering the following metrics:

- CPU, Memory and Disk Space usage - the most common things to monitor on the VMs;
- Number of containers in “running” state. We can explicitly set the number of containers that should be running, and if the number changes - something is probably wrong and worth investigating;
- Highest Imported block Number from the Meter node as well as blocks imported per minute rate to make sure our blockchain node is not stuck

Relayer oracles require funds on each of the chains to pay for confirmation transactions. We also observe current balances of our relayer address and also track the balances of bridge smart contracts
 
### Monitoring implementation

CPU, Memory and Disk usage metrics as well as InfluxDB connection configuration is covered by default configuration file provided above. To gather all the other metrics from Meter node you can download and install the additional telegraf configuration file using command below:

```bash
sudo wget -O /etc/telegraf/telegraf.d/meter-node.conf https://raw.githubusercontent.com/protofire/monitoring/main/telegraf/meter-node.conf
```

The Telegraf [docker input plugin](https://github.com/influxdata/telegraf/tree/master/plugins/inputs/docker) is used to track the number of running containers, and the  Highest Imported Block is queried from the Meter node via the Telegraf [http input plugin](https://github.com/influxdata/telegraf/tree/master/plugins/inputs/http). To gather relayer instance metrics get the following file:

```bash
sudo wget -O /etc/telegraf/telegraf.d/eth-mtr-bnb-relayer.conf https://raw.githubusercontent.com/protofire/monitoring/main/telegraf/eth-mtr-bnb-relayer.conf
```

It will track the number of running containers in the same manner as for the Meter node. In addition this configuration file uses the Telegraf [http input plugin](https://github.com/influxdata/telegraf/tree/master/plugins/inputs/http) to issue requests to different blockchains RPC endpoints and to get the balance for given accounts. Taking into account that the node’s response contains the balance in a form of hexadecimal string we had to use the Telegraf [converter processor plugin](https://github.com/influxdata/telegraf/tree/master/plugins/processors/converter) here. It helped us to convert the hexadecimal strings to float values. After downloading the config file open it with the text editor of your choice and replace the following template variables:

- ETHEREUM_RPC_ENDPOINT
- METER_RPC_ENDPOINT
- BSC_RPC_ENDPOINT
- ETHEREUM_RELAYER_ADDRESS
- ETHEREUM_BRIDGE_ADDRESS
- METER_RELAYER_ADDRESS
- METER_BRIDGE_ADDRESS
- BSC_RELAYER_ADDRESS
- BSC_BRIDGE_ADDRESS

In addition the relayer’s Telegraf agent will gather logs from the container with the Telegraf [docker_log input plugin](https://github.com/influxdata/telegraf/tree/master/plugins/inputs/docker_log)

The resulting Grafana dashboard for this project can be found [here](https://github.com/protofire/monitoring/blob/main/grafana-dashboards-influxdb/meter-passport-relayer-project.json)

## Avalanche-Ethereum Bridge project
### Description

Avalanche bridge is another implementation of ChainSafe Chanibridge that connects Avalanche C-Chain and Ethereum Mainnet. For this project we are running four instances on Google Cloud Platform - 2 Ethereum nodes (OpenEthereum and Geth), Avalanche node and the relayer instance.

### Key metrics

Same as with the Meter project, from the node and the relayer instances we are gathering the following metrics:
- CPU, Memory and Disk Space usage;
- Number of containers in “running” state
- Highest Imported block Numbers as well as blocks imported per minute rate to make sure our blockchain nodes are not stuck

Relayer oracles require funds on each of the chains to pay for confirmation transactions. We also observe current balances of our relayer address and also track the balances of bridge smart contracts
 
Additionally we also gather the amount of money staked in AVAX on our validator to track the state of that funds.

### Monitoring implementation

In addition to the basic Telegraf configuration file described above we use the following extended configurations. The file for Openethereum node can be downloaded with the command below:

```bash
sudo wget -O /etc/telegraf/telegraf.d/openethereum-node.conf https://raw.githubusercontent.com/protofire/monitoring/main/telegraf/openethereum-node.conf
```

If you are running Geth node - consider using the following file instead:

```bash
wget -O /etc/telegraf/telegraf.d/geth-node.conf https://raw.githubusercontent.com/protofire/monitoring/main/telegraf/geth-node.conf
```

In the files above we use the Telegraf [http_response input plugin](https://github.com/influxdata/telegraf/tree/master/plugins/inputs/http_response) to see whether the service is listening on a corresponding port. In addition the Telegraf [http input plugin](https://github.com/influxdata/telegraf/tree/master/plugins/inputs/http) is used to issue RPC requests to nodes’ endpoints to get the Highest Imported Block number and current synchronization status

The configuration file for Avalanche node is pretty the same with minor changes for Avalanche API. You can find it here:

```bash
sudo wget -O /etc/telegraf/telegraf.d/avalanche-node.conf https://raw.githubusercontent.com/protofire/monitoring/main/telegraf/avalanche-node.conf
```

The Telegraf [docker input plugin](https://github.com/influxdata/telegraf/tree/master/plugins/inputs/docker) is used to track the number of running containers. In addition to that we are using the Telegraf [http input plugin](https://github.com/influxdata/telegraf/tree/master/plugins/inputs/http) to get the balances of the relayer and the bridge accounts. It can be downloaded with the following command:

```bash
sudo wget -O /etc/telegraf/telegraf.d/avax-eth-relayer.conf https://raw.githubusercontent.com/protofire/monitoring/main/telegraf/avax-eth-relayer.conf
```

After downloading the file open it and replace the following template variables:
- ETHEREUM_RPC_ENDPOINT
- AVALANCHE_RPC_ENDPOINT
- ETHEREUM_RELAYER_ADDRESS
- ETHEREUM_BRIDGE_ADDRESS
- AVALANCHE_RELAYER_ADDRESS
- AVALANCHE_BRIDGE_ADDRESS 

The resulting Grafana dashboard for this project can be found [here](https://github.com/protofire/monitoring/blob/main/grafana-dashboards-influxdb/ethereum-avalanche-relayer-project.json) 

## Secret Network project
### Description

Secret Network is an open source blockchain platform that provides a security layer for the blockchain networks. It allows end users to interact securely with encrypted smart contracts bringing privacy in the blockchain world. We host a Secret Network validator on the MS Azure cloud (as this is the only cloud that supports SGX modules now)

### Key metrics

On the Secret Network project we collect the following metrics:
- CPU, Memory and Disk Space usage;
- Highest Imported block Number from the Secret node as well as blocks imported per minute rate to make sure our blockchain node is not stuck
- Validator state. To track the validator public status we decided to use https://api.secretapi.io service and it’s API. The Telegraf [http](https://github.com/influxdata/telegraf/tree/master/plugins/inputs/http) input plugin was used to query the data from the API.

### Monitoring implementation

To download and use extended Telegraf configuration file for Secret network node run:

```bash
sudo wget -O /etc/telegraf/telegraf.d/secret-node.conf https://raw.githubusercontent.com/protofire/monitoring/main/telegraf/secret-node.conf
```

Make sure you’ve replaced the `OPERATOR_ADDRESS` template variable in this configuration file

The corresponding Grafana dashboard can be downloaded [here](https://github.com/protofire/monitoring/blob/main/grafana-dashboards-influxdb/secret-network-project.json)

## xDAI-Ethereum Bridge project
### Description

Unlike Avalanche and Meter, xDAI network is using another implementation of bridge technologies, the POA TokenBridge. The xDAI implementation of POA TokenBridge connects xDAI and Ethereum Mainnet and allows transferring DAI tokens from Mainnet to xDAI coins on the xDAI network. We run the relayer and the validator instance on the xDAI network

The xDAI-Ethereum Bridge project infrastructure is quite complex and runs in the docker-compose based environment on AWS. These containers include an xDAI node and a set of relayer containers. To get the copy of that infrastructure installed on your system use the official xDAI repository to deploy the bridge oracle

Also it is worth mentioning that for the Ethereum Mainnet node we use the RPC endpoint shared with other projects, so we do not explicitly monitor it for the xDAI project

### Key metrics

We are gathering the following metrics from the docker-compose environment:
- CPU, Memory and Disk Space usage;
- Number of containers in “running” state;
- Highest Imported block Number from the xDAI node as well as blocks imported per minute rate to make sure our blockchain node is not stuck;
- Validator balance;

### Monitoring implementation

The rpc endpoint of the node is not exposed in this infrastructure. It prevents us from using the well-known Telegraf [http input plugin](https://github.com/influxdata/telegraf/tree/master/plugins/inputs/http) to get required metrics from the node’s RPC endpoint. Instead we  decided to use the [exec input plugin](https://github.com/influxdata/telegraf/tree/master/plugins/inputs/exec) to run `docker exec` command and get information directly from the docker container. With this solution we were able to send RPC requests from inside a container to itself with `curl` utility.

We use the [docker input plugin](https://github.com/influxdata/telegraf/tree/master/plugins/inputs/docker) to track the number of running containers

The resulting extension configuration for Telegraf can be downloaded by running:

```bash
sudo wget -O /etc/telegraf/telegraf.d/xdai.conf https://raw.githubusercontent.com/protofire/monitoring/main/telegraf/xdai.conf
```

Here is the [link](https://github.com/protofire/monitoring/blob/main/grafana-dashboards-influxdb/xdai-project.json) for the corresponding Grafana dashboard for this project

# Armanino monitoring solution
## Key concepts

Armanino is running its own blockchain nodes to receive the information that they can rely on from different blockchain networks. Then this information is getting transformed, handled and presented to the end user as a verified source of information backed up by Armanino’s reputation

Since Armanino’s reputation is at stake, we were mainly focused on running a reliable and secure workload. Unlike Protofire, which is running a cross-cloud environment, all the blockchain nodes hosted by Armanino are located on AWS. To comply with Well Architected Framework it was reasonable to use native AWS CloudWatch in addition to AWS Grafana Managed service and AWS ElasticSearch managed service.
Since all the nodes were hosted on AWS we decided to use AWS Cloudwatch as a storage for all metrics data. Basic AWS CloudWatch metrics do not include any information about instance’s disk usage, so, taking into account that this metric is crucial for blockchain nodes we decided to extend the basic CloudWatch metrics range with the Amazon CloudWatch Agent. To install Amazon CloudWatch Agent on Amazon Linux 2 instances we used the following script:

```bash
#!/bin/bash
sudo yum install amazon-cloudwatch-agent.x86-64
sudo systemctl enable amazon-cloudwatch-agent.service
```

We’ve prepared Amazon Cloudwatch Agent configuration files for each type of node Armanino uses. They will be listed below each in a corresponding section. If you decide to use them, download the configuration files and place them into the `/opt/aws/amazon-cloudwatch-agent/etc/` directory. After that use the following commands to restart the Amazon CloudWatch Agent:

```bash
sudo systemctl restart amazon-cloudwatch-agent.service
```

The logs retrieval mechanism appeared to be more complex than it was for metrics. One of the reasons is that some nodes are running blockchain software as a system daemon, while others as the docker containers. As a result each node had its own log file path as well as log file structure. To deal with all these peculiarities we decided to choose [logstash](https://www.elastic.co/logstash/) as the ETL (extract, transform, load) tool. One of the important benefits of the logstash is the ability to send logs into the AWS Elasticsearch directly. Taking into account that logstash is written on Java we decided to run it in docker containers to not to install the Java environment into the node itself

To implement this solution both docker and docker-compose should be installed on each blockchain node. For docker and docker-compose installation we used the following script:

```bash
#!/bin/bash
sudo amazon-linux-extras install -y docker
sudo service docker start
sudo usermod -a -G docker ec2-user
sudo chkconfig docker on
sudo curl -L https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose version
```

Next - create `~/elasticsearch/` directory on each node to keep all the files required to run logstash agent:

```bash
mkdir -p ~/elasticsearch
```

According to our solution this directory should contain:
- ./logstash/Dockerfile - this file contains the directives for docker to build the logstash container with the AWS Elasticsearch output plugin
- ./config/<NODE_NAME>.conf - a logstash configuration file
- ./docker-compose.yml - docker-compose file to build and run a logstash container

To run logstash agent on a node use the following commands:

```bash
cd ~/elasticsearch
docker-compose up -d
```

Below in this article we will show both Amazon CloudWatch Agent configuration files and the Elasticsearch configurations, so you can run the very same monitoring system that Armanino is using. When using open sourced configuration files please make sure to replace `AWS_ELASTICSEARCH_ENDPOINT` and `AWS_ELASTICSEARCH_REGION` template variables in `~/elasticsearch/config/*.conf` files with your own values. You can get these variables as an output of AWS Elasticsearch service deployment. We are not providing any code examples for AWS Elasticsearch deployment as this is a relatively simple process that can be done within AWS UI.

## Key data
As all the nodes are used in the nearly same manner we are striving for standardization. Thus, we are gathering almost the same metrics for all the nodes. Usually, we want to receive the following metrics:
- CPU utilization;
- Used Memory; 
- Disk Space usage;

Also we are ingesting logs into Elasticsearch and transforming them to receive the following data:
- Blockchain node status
- Blockchain node height
- Error-level messages

## Bitcoin node
### Monitoring implementation

Amazon CloudWatch Agent configuration file we used for Bitcoin node can be downloaded with:

```bash
sudo wget -O /opt/aws/amazon-cloudwatch-agent/etc/config.json https://raw.githubusercontent.com/protofire/monitoring/main/aws-cloudwatch-agent-configs/bitcoin-node.json
```

### Logging implementation

The `~/elasticsearch/` directory content for bitcoin nodes can be [here](https://github.com/protofire/monitoring/tree/main/logstash/bitcoin)

For the Bitcoin node we are splitting the logs into two categories - the block update logs and all the other logs. 
The first category is receiving all the logs with `UpdateTip` text. Logstash parses the string, finds the BlockNumber and sends this BlockNumber as the integer value to the Elasticsearch. Based on that logs we have set up the ElasticSearch Monitor that sends the alert if the block is not appearing for too long

The second category is all the other logs that are simply passed to the ElasticSearch and then checked against predefined rules to discover the error messages if there are such

## Ethereum node
### Monitoring implementation

Amazon CloudWatch Agent configuration file we used for Ethereum node can be downloaded with:

```bash
sudo wget -O /opt/aws/amazon-cloudwatch-agent/etc/config.json https://raw.githubusercontent.com/protofire/monitoring/main/aws-cloudwatch-agent-configs/ethereum-node.json
```

### Logging implementation

The `~/elasticsearch/` directory content for ethereum nodes can be found [here](https://github.com/protofire/monitoring/tree/main/logstash/ethereum)

## Ethereum 2 node
### Monitoring implementation

Amazon CloudWatch Agent configuration file we used for Ethereum 2 node can be downloaded with:

```bash
sudo wget -O /opt/aws/amazon-cloudwatch-agent/etc/config.json https://raw.githubusercontent.com/protofire/monitoring/main/aws-cloudwatch-agent-configs/ethereum2-node.json
```

### Logging implementation

The `~/elasticsearch/` directory content for ethereum nodes can be found [here](https://github.com/protofire/monitoring/tree/main/logstash/ethereum2)

We are running Teku client as the ETH2 client. Logstash ensures that the logs were written by Teku and then parses the configuration file. It fetches the block number and updates log lines by searching for the `Head slot` keyword and extracting the block number as an integer value. All the other logs are ingesting in the Elasticsearch as is with fields like `log_level` and `time` being parsed already, so we are able to configure the necessary monitors in Kibana

## Binance Chain node
### Monitoring implementation

Amazon CloudWatch Agent configuration file we used for the Binance Chain node can be downloaded with:

```bash
sudo wget -O /opt/aws/amazon-cloudwatch-agent/etc/config.json https://raw.githubusercontent.com/protofire/monitoring/main/aws-cloudwatch-agent-configs/binance-node.json
```

### Logging implementation

The `~/elasticsearch/` directory content for Binance nodes can be found [here](https://github.com/protofire/monitoring/tree/main/logstash/binance)

Logstash  fetches the block number and updates log lines by searching for the `Executed block` keyword and extracting the block number as an integer value. All the other logs are ingesting in the Elasticsearch as is with fields like `log_level` and `time` being parsed already, so we are able to configure the necessary monitors at the Kibana

## Chainlink node
### Monitoring implementation

Amazon CloudWatch Agent configuration file we used for Chainlink node can be downloaded with:

```bash
sudo wget -O /opt/aws/amazon-cloudwatch-agent/etc/config.json https://raw.githubusercontent.com/protofire/monitoring/main/aws-cloudwatch-agent-configs/chainlink-node.json
```

### Logging implementation

The `~/elasticsearch/` directory content for Chainlink nodes can be found [here](https://github.com/protofire/monitoring/tree/main/logstash/chainlink)

Chainlink runs in a docker container. Logstash checks system logs, greps the docker logs and parses the log line. It splits the fetched log into two categories - those that contain the block number and all the others. To grep the block number logstash searches for `blockNumber` keyword and extracts the block number as an integer value.

## Avalanche node
### Monitoring implementation

Amazon CloudWatch Agent configuration file we used for Avalanche node can be downloaded with:

```bash
sudo wget -O /opt/aws/amazon-cloudwatch-agent/etc/config.json https://raw.githubusercontent.com/protofire/monitoring/main/aws-cloudwatch-agent-configs/avalanche-node.json
```

### Logging implementation

The `~/elasticsearch/` directory content for Avalanche nodes can be found [here](https://github.com/protofire/monitoring/tree/main/logstash/avalanche)

Avalanche is not writing the block number information into the logs. To get this information we decided to use the `httpPoller` module for logstash which is used to query the HTTP endpoint periodically and put the output as the log line

All the other logs are parsed for the date-time fields and loaded into Elasticsearch

## Tron node
### Monitoring implementation

Amazon CloudWatch Agent configuration file we used for Tron node can be downloaded with:

```bash
sudo wget -O /opt/aws/amazon-cloudwatch-agent/etc/config.json https://raw.githubusercontent.com/protofire/monitoring/main/aws-cloudwatch-agent-configs/tron-node.json
```

### Logging implementation
The `~/elasticsearch/` directory content for Tron nodes can be found [here](https://github.com/protofire/monitoring/tree/main/logstash/tron)

Tron is written in Java which means it is creating a multi-line logs. To extract these logs we are using a `multi-line` logstash codec that checks for the `^%{TIME}` pattern, which defines that the new log is always starting with a date. Then logstash extracts the BlockNumber by searching for the `BlockCapsule` string and puts the log data into the Elasticsearch

## Filecoin monitoring solution
For the Filecoin project we don’t use the same system as for our other projects, as this project has separate monitoring infrastructure. But you might be interested in [Grafana dashboards](https://grafana.com/orgs/openworklabbot) that we are using to monitor the Nodes health state
 


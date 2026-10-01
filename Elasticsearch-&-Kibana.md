# Installing Elasticsearch & Kibana
> ### **Overview**
> #### _1. [Introduction](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Elasticsearch-&-Kibana#introduction)_
> #### _2. [Elasticsearch](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Elasticsearch-&-Kibana#elasticsearch)_
>    - _[Installation](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Elasticsearch-&-Kibana#installation)_
> #### _3. [Kibana](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Elasticsearch-&-Kibana#kibana)_

***

## Introduction
Elasticsearch and Kibana are both tools part of the Elastic Stack suite. Each have a function in the Elastic Stack, with Elasticsearch being the search engine and Kibana being the user interface. Together, they are used analyze and monitor logs.

## Elasticsearch
### Installation
> _[Installation From Elastic](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-with-debian-package)_

Before installing, make sure you run the following commands below:
- `sudo apt update`
- `sudo apt install gnupg`

These will allow you to install the signed package for Elasticsearch. Without them, you'll encounter an error when trying to run the `gpg` command. After running the above commands, start below on the process to install Elasticsearch onto your Debian machine.

1. Import the Elasticsearch PGP key
> `wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg`

2. Install Elasticseach
> `sudo apt-get install apt-transport-https`
>
> `echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/9.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-9.x.list`
>
> `sudo apt-get update && sudo apt-get install elasticsearch`

#### Enable & Configuration
After installing, you will need to enable and start the service, as well as configuring it.

1. Enable & Start
   - NOTE: I encountered an issue where I couldn't start the service due to not having enough memory to run it. This is where configuration comes in.
> sudo systemctl daemon-reload
>
> sudo systemctl enable elasticsearch.service
>
> sudo systemctl start elasticsearch.service

2. Configurations

## Kibana
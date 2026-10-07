# Installing Elasticsearch & Kibana
> ### **Overview**
> #### _1. [Introduction](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Elasticsearch-&-Kibana#introduction)_
> #### _2. [Elasticsearch](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Elasticsearch-&-Kibana#elasticsearch)_
>    - _[Installation](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Elasticsearch-&-Kibana#installation)_
>    - _[Enable & Configure](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Elasticsearch-&-Kibana#enable--configuration)_
> #### _3. [Kibana](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Elasticsearch-&-Kibana#kibana)_
>    - _[Installation](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Elasticsearch-&-Kibana#installation-1)_
>    - _[Enable & Configure](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Elasticsearch-&-Kibana#enable--configuration-1)_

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
   1. NOTE: I encountered an issue where I couldn't start the service due to not having enough memory to run it. This is where configuration comes in.
   > sudo systemctl daemon-reload
   >
   > sudo systemctl enable elasticsearch.service
   >
   > sudo systemctl start elasticsearch.service

2. Configurations
> _[JVM Configuration](https://www.elastic.co/docs/reference/elasticsearch/jvm-settings)_
>
> _[Node Configuration](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-with-debian-package#first-node)_
   1. JVM:
      - If you encounter an issue where you cannot start the elasticsearch service, this usually means you don't have enough space for it. This can be solved by creating a dedicated config file for JVM args. To do this, you need to go to the directory `/etc/elasticsearch/jvm.options.d/` and create a new file called `[FILE NAME].options`.
      - Afterwards, within your options file, set the amount of memory needed. For this, I just used `-Xmx2g`, although you can allocate more if you need to.
      - Any changes to the configs requires a restart of the service and a little patience with the system. Run `sudo systemctl restart elasticsearch.service` to restart the service, it may take some time for it to complete. If it is successful, you should see that the service is enabled and active.
   2. Nodes:
      - After configuring the JVM options, you can begin to setup the nodes for your elasticsearch cluster. For the first node in your cluster, you'll need to edit the `elasticsearch.yml` file.
      - [Troubleshooting 1: Host Network Error](https://stackoverflow.com/questions/69026549/elasticsearch-not-working-when-open-network-to-remote)
      - Troubleshooting 2: Determining the issue, NodeClosedException is what I am encountering.
      - Troubleshooting 3: Got exit status 78, but then I got 137 after fiddling with the heap amount. [This](https://discuss.elastic.co/t/error-elasticsearch-exited-unexpectedly-with-exit-code-137/361047) proved useful (although didn't work).
      - SOLUTION: I ended up fixing this by changing the heap amount to 4 GB

## Kibana
### Installation
> _[Installation From Elastic](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-kibana-with-debian-package)_

Before installing, make sure you run the following commands below:
- `sudo apt update`
- `sudo apt install gnupg`

These will allow you to install the signed package for Kibana. Without them, you'll encounter an error when trying to run the `gpg` command. After running the above commands, start below on the process to install Kibana onto your Debian machine.

1. Import the Elasticsearch PGP key
> `wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg`

2. Install Elasticseach
> `sudo apt-get install apt-transport-https`
>
> `echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/9.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-9.x.list`
>
> `sudo apt-get update && sudo apt-get install kibana`

#### Enable & Configuration
1. Enable & Start
   > sudo systemctl daemon-reload
   >
   > sudo systemctl enable kibana.service
   >
   > sudo systemctl start kibana.service
   >
   > sudo systemctl status kibana.service
2. Enroll
   > http://[IP ADDRESS]:5601/?code=[CODE] (http://192.168.100.211:5601/?code=724667)
   >  - You need to change the server.host option in `kibana.yml` to the IP address of the machine running Kibana, otherwise if you leave it as localhost, you won't be able to access the webpage from other devices in the network.
   1. Generate an enrollment token from your Elasticsearch node and paste it into the Kibana web interface to enroll it
   2. Log in with the user `elastic` and the password generated when you first installed Elasticsearch
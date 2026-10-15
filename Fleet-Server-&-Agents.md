# Installing Fleet Server & Agents
> ### **Overview**
> #### _1. [Introduction](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Fleet-Server-&-Agents#introduction)_
> #### _2. [Fleet Server](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Fleet-Server-&-Agents#fleet-server)_
>    - _[Installation](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Fleet-Server-&-Agents#installation)_
>    - _[Adding a Fleet Server](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Fleet-Server-&-Agents#adding-a-fleet-server)_
> #### _3. [Agents](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Fleet-Server-&-Agents#agents)_
>    - _[Installation](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Fleet-Server-&-Agents#installation-1)_
>    - _[Enable & Configure](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Elasticsearch-&-Kibana#enable--configuration-1)_

***

## Introduction
Agents & Fleet servers allow Elasticsearch to communicate and log other devices on the system.

NOTE: Remove Fleet Server from Saturn! Remove agent from Saturn & Kibana, remake the Fleet Server to fix issues

## Fleet Server
### Installation
> _[Installation From Elastic](https://www.elastic.co/docs/reference/fleet/add-fleet-server-mixed)_
Make sure you have the correct settings in your `kibana.yml` file before beginning to manage Fleet, otherwise it won't work correctly.
1. Go to `/usr/share/kibana/bin`
2. Type in `./kibana-encryption-keys generate -i`
   1. `-i` makes the command interactive
   2. Select `y` for all, then save them to a sample file where your Kibana configuration is `/etc/kibana/`
3. Copy and paste from the sample file to your kibana configuration file `kibana.yml`
4. Restart Kibana
5. Go into your Elasticsearch server and add the following line to the configuration file `elasticsearch.yml`
   1. `xpack.security.authc.api_key.enabled: true`
   2. Security should already be enabled, just add the top line below it
6. Restart Elasticsearch
### Adding a Fleet Server
The next part is to add a new Fleet server. This is required before adding agents to it.
1. Access your Kibana server using the URL provided when creating the server.
2. Scroll down to the Fleet tab in the left tab of the site
3. Once in Fleet, add a new Fleet server
   1. Make sure the address is a url, set it to `https://[KibanaIP]:8220`
   1. Below are the commands needed to setup an agent:

## Agents
### Installation
> _[Installation From Elastic](https://www.elastic.co/docs/reference/fleet/install-fleet-managed-elastic-agent)_
Installing the first agent happens directly after installing the Fleet server.
1. Setup your Fleet server, then add your first agent
   1. For Debian Linux, use the following commands:
```
curl -L -O https://artifacts.elastic.co/downloads/beats/elastic-agent/elastic-agent-9.5.4-amd64.deb
sudo ELASTIC_AGENT_FLAVOR=servers dpkg -i elastic-agent-9.5.4-amd64.deb
sudo systemctl enable elastic-agent
sudo systemctl start elastic-agent
sudo elastic-agent enroll \
  --fleet-server-es=https://192.168.100.210:9200 \
  --fleet-server-service-token=AAEAAWVsYXN0aWMvZmxlZXQtc2VydmVyL3Rva2VuLTE3OTE0OTAwNTM2MjY6V0p3enpNTGZSMkdCemYyUUplaDRlUQ \
  --fleet-server-policy=fleet-server-policy \
  --fleet-server-es-ca-trusted-fingerprint=cf001a187140fb6fc449ec496e3b67a84bc1dcda59f37e7098df73f0374d706f \
  --fleet-server-port=8220
```
   1. For Windows, use the following commands
```
$ProgressPreference = 'SilentlyContinue'
Invoke-WebRequest -Uri https://artifacts.elastic.co/downloads/beats/elastic-agent/elastic-agent-9.5.5-windows-x86_64.zip -OutFile elastic-agent-9.5.5-windows-x86_64.zip 
Expand-Archive .\elastic-agent-9.5.5-windows-x86_64.zip -DestinationPath .
cd elastic-agent-9.5.5-windows-x86_64
.\elastic-agent.exe install --url=https://192.168.100.211:8220 --enrollment-token=OE1reUhhRUJXVnRyT1gtYWowbTI6bXZTcVBTazluSXByOUlVdk1RbEdkQQ==
```

## Configurations
### ILM & Data Retention
> _[ILM Configuration Policy by Elastic](https://www.elastic.co/docs/manage-data/lifecycle/index-lifecycle-management/configure-lifecycle-policy)_
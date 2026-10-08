# Installing Fleet Server & Agents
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
Agents & Fleet servers allow Elasticsearch to communicate and log other devices on the system.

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

## Agents
### Installation
> _[Installation From Elastic](https://www.elastic.co/docs/reference/fleet/install-fleet-managed-elastic-agent)_
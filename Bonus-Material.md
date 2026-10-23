# Bonus Content
> ### **Overview**
> #### _1. [Introduction](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Bonus-Material#introduction)_
> #### _2. [Configure HTTPS for Kibana](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Bonus-Material#configure-https-for-kibana)_
>    - _[Installation](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Elasticsearch-&-Kibana#installation)_
>    - _[Enable & Configure](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Elasticsearch-&-Kibana#enable--configuration)_
> #### _3. [Add an Elasticsearch node](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Bonus-Material#add-an-elasticsearch-node)_
>    - _[Installation](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Elasticsearch-&-Kibana#installation-1)_
>    - _[Enable & Configure](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Elasticsearch-&-Kibana#enable--configuration-1)_
> #### _4. [Update The Stack](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Bonus-Material#update-the-stack)_
>    - _[Installation](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Elasticsearch-&-Kibana#installation-1)_
>    - _[Enable & Configure](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Elasticsearch-&-Kibana#enable--configuration-1)_

***

## Introduction
Bonus material once the main stack is setup.

## Configure HTTPS for Kibana
### Configuration
> _[Configure HTTPS](https://www.elastic.co/docs/deploy-manage/security/set-up-basic-security-plus-https)_

``/usr/share/elasticsearch/bin/``

1. Create a certificate request on the Kibana server
   > `/usr/share/elasticsearch/bin/elasticsearch-certutil csr -name kibana-server -dns 192.168.100.211,192.168.100.211`
1. Send it to the primary Elasticsearch node server via `scp`
1. Sign the certificate, send it to a zip file
   > `/usr/share/elasticsearch/bin/elasticsearch-certutil cert kibana-server.csr --self-signed --pem`
1. Send the zip file back to the Kibana server, unzip the contents
1. Put the contents in the `/etc/kibana` directory
1. Edit the `kibana.yml` file to include the following:

```yaml
server.ssl.enabled: true
server.ssl.certificate: $KBN_PATH_CONF/kibana-server.crt
server.ssl.key: $KBN_PATH_CONF/kibana-server.key
```

How to use certutil provided by Elasticsearch:
- https://www.elastic.co/docs/reference/elasticsearch/command-line-tools/certutil

## Add an Elasticsearch node
### Configuration
> _[Hot-Warm-Cold Architecture](https://www.elastic.co/blog/implementing-hot-warm-cold-in-elasticsearch-with-index-lifecycle-management)_

#### The Hot Node
Before setting up an Elasticsearch node on your Kibana server to act as a cold node, designate the existing Elasticsearch server to being the hot node. To do this, go into your ``elasticsearch.yml`` configuration file and add the following line to it:
> `node.attr.data: hot`

This will designate the node as hot. Ensure you restart the service afterwards.

#### The Cold Node
To set up the cold node on the Kibana server, you'll need to install Elasticsearch on it. Follow [this](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Elasticsearch-%26-Kibana#elasticsearch) guide to do so.

Afterwards, you'll need to join the node to the Elasticsearch cluster. Ensure that you DO NOT start the service before you join the node to the cluster. If you start Elasticsearch before you join it, you will need to reinstall the service. Once you've joined the new node to the existing cluster, you can start the service and configure the YAML and JVM args. Set the name of the cluster to the one in the first node. Then set the network host to `0.0.0.0`.

Another task you need to perform is to configure the node settings for Kibana. In the `node.options` file, you will need to reduce the `--max-old-space-size` setting from its default. Reducing it to half its size to match with how much memory your machine has as well as how much memory Elasticsearch will prevent bottlenecking. As well, in your Elasticsearch settings, you will need to reduce the amount of memory usage as well. In the case for my own system, setting Elasticsearch to use 1 GB prevented any more bottlenecks from occurring. This can be done via copying the `jvm.options` file into `jvm.options.d/[FILENAME].options` and changing the values there.

Then, in your `elasticsearch.yml` settings, edit the node attribute section to include this within it:
> `node.attr.data: cold`

This will designate this node as the cold node. Once you have completed that, you can log into your Kibana interface to configure an Index Policy to manage hot/warm/cold architecture and storage.

## Update The Stack
### Upgrade Elasticsearch
> _[Upgrade Elasticsearch Docs](https://www.elastic.co/docs/deploy-manage/upgrade/deployment-or-cluster/elasticsearch)_

### Upgrade Kibana
> _[Upgrade Kibana Docs](https://www.elastic.co/docs/deploy-manage/upgrade/deployment-or-cluster/kibana)_
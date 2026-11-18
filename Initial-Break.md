# The Initial Break
> ### **Overview**
> #### _1. [Hints](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Initial-Break#hints)_
> #### _2. [What Occurred](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Initial-Break#what-occurred)_
> #### _3. [Troubleshooting & Solutions](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Initial-Break#troubleshooting--solutions)_
>    - #### _[Saturn](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Initial-Break#saturn)_
>    - #### _[Titan](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Initial-Break#titan)_
> #### _4. [Java4Shell Vulnerability](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Initial-Break#troubleshooting--solutions)_

***

## Hints
Below are a list of hints given for fixing the stack:

1. More than one issue to solve to fix the stack
1. Where are RAM values configured, and are they reasonable for the workload and available memory?

## What Occurred
An engineer has broken something within the stack. It's something smaller, but has large ramifications. A week or two is given to fix the stack. Multiple parts are broken.

#### Objective Dates
- Start: 11-10-2026
- End: 11-20-2026

## Troubleshooting & Solutions

### Initial Problems

#### Saturn
1. Elasticsearch was disabled, so I had to enable it again
1. Elasticsearch could not be started as there was an access error for "/var/lig", which lead me to check the YAML config file again.
1. Spelling errors were amended in the YAML file, along with correcting the port used for Elasticsearch
1. Restarted Elasticsearch to apply the changes again
1. Checked JVM args again, Elasticsearch should have no more than 50% of memory allocated to it
   - Saturn has 8GB allocated, so Elasticsearch is given 4GB for min/max args. As there are no other ELK services (other than Agent) running on Saturn, this amount can be allocated to it safely

#### Titan
1. Kibana was disabled, so I had to enable it as well
1. Kibana also had some spelling errors I needed to amend
1. Kibana could not be restarted, as it failed with "Start request repeated too quickly"
1. Put `--max-old-space-size` back to defaults to ensure Kibana loads up right
1. Kibana tried to access non-existent file in directory: `FATAL  Error: ENOENT: no such file or directory, open '/var/lib/kibana/supercoolawesomecert.crt'`
1. Changed it back to the correct file: `/var/lib/kibana/ca_1791398087354.crt`
1. Was able to access Kibana's UI again
1. Fleet held this error when accessing it: "Cannot read existing Message Signing Key pair". Look into this next
   - I had the old keys saved to a sample file generated some time ago, so I was able to use those to fix the error message
   - Upon comparison with the old key I had saved, the key in the YAML file had been tampered with and had a character removed from it, causing the issue
   - Had I not have them on hand, doing the methods listed here would have resolved the issue: https://github.com/elastic/kibana/issues/176528#issuecomment-1936330383
1. Titan Elasticsearch was no longer connected as an Elasticsearch node, so I need to reconnect it
   - When I reinstalled Elasticsearch on Titan01, it installed as 9.5.6. Because of this, I needed to update the Saturn node before adding it back into the cluster
   - Because the node was disconnected, the cluster health became yellow. I reinstalled Elasticsearch on Titan and added it to the cluster. After configuring it, the cluster health returned back to green
1. Windows Application Events in Data Set Quality became poor once the stack broke
   - Windows applications had degraded docs
   - logs-system.application had component templates in it that weren't created
<img width="606" height="685" alt="image" src="https://github.com/user-attachments/assets/7614e960-5203-4815-bef5-a9a566ae5de0" />
<img width="1002" height="619" alt="image" src="https://github.com/user-attachments/assets/719785ac-6219-4cd9-940e-e143b080258b" />
<img width="493" height="417" alt="image" src="https://github.com/user-attachments/assets/f90b0222-750c-4f90-b0ce-0b1545370afb" />

   - Removed uncreated component templates
   - After removal, it appears as though degradation has been reduced.
<img width="992" height="280" alt="image" src="https://github.com/user-attachments/assets/d3d7b3a7-72ff-42fa-b854-d6555ae7d051" />

11. Reduced memory usage for Titan
   - Reduced Elasticsearch from 4GB to 1GB as Titan only has 4GB allocated to it
   - Reduced Kibana's node memory from 4GB to 2GB, however, that still puts usage at 3GB
   - Reduced Kibana's node memory down to 1GB to keep memory usage from both Kibana and Elasticsearch together at 2GB out of 4GB total
   - Too much memory allocated to either can cause bottleneck issues when it comes to the website and getting information
   - After reconfiguring memory usage, I noticed that Kibana's interface ran a bit faster compared to before

#### Dione

1. Happy camper! (I think?)

#### Java4Shell
Java4Shell is a new JVM vulnerability that was discovered on 11-17-2026. This vulnerability affects Java versions 17 through 24. Elastic 9.0.1 runs specifically on Java 17 or later, putting it in a vulnerable state. One of the fixes includes updating and starting a new Java runtime instance and restarting all programs that require Java. Temporary fixes include:
- `-XX:-UseBASE64Intrinsics`
- `-XX:UseAVX=2`

Sources:
- https://threatdefence.com/article/java4shell-cve-2026-114938-openjdk-rce-patching-hunting
- https://www.elastic.co/docs/reference/elasticsearch/clients/java/setup/installation
- https://blackpointcyber.com/blog/java4shell-cve-2026-114938-java-base64-decoder-flaw/
- https://www.cybersecuritydive.com/news/java-vulnerability-oracle-ai-java4shell/875029/

<br>
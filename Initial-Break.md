# The Initial Break
> ### **Overview**
> #### _1. [Hints](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Initial-Break#hints)_
> #### _2. [What Occurred](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Initial-Break#what-occurred)_
> #### _3. [Troubleshooting & Solutions](https://github.com/K-Trujillo/LC-SOC-Internship/wiki/Initial-Break#troubleshooting--solutions)_

***

## Hints
Below are a list of hints given for fixing the stack:

1. More than one issue to solve to fix the stack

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

#### Titan
1. Kibana was disabled, so I had to enable it as well
1. Kibana also had some spelling errors I needed to amend
1. Kibana could not be restarted, as it failed with "Start request repeated too quickly"
1. Put `--max-old-space-size` back to defaults to ensure Kibana loads up right
1. Kibana tried to access non-existent file in directory: `FATAL  Error: ENOENT: no such file or directory, open '/var/lib/kibana/supercoolawesomecert.crt'`
1. Changed it back to the correct file: `/var/lib/kibana/ca_1791398087354.crt`
1. Was able to access Kibana's UI again
1. Fleet held this error when accessing it: "Cannot read existing Message Signing Key pair". Look into this next
> xpack.encryptedSavedObjects.encryptionKey: df7de17dd8eb5d608b8313e7cd0bf05801dd05fc41af5a00e2feb2f88c77312
> 
> xpack.reporting.encryptionKey: 2af1e86c564b90f3ccc99dcb5252dd0ddebe788eb5d732e361a51f38551bb283
> xpack.security.encryptionKey: d7ce7def603ab5df23bbfa6412d956667cd7a187b2b9c98d2d3a6621f9cb2503

> xpack.encryptedSavedObjects.encryptionKey: df7de17dd8eb5d608b8313e7cd0bf05801dd05fc41af5a00e2feb2f88c77312
> 
> xpack.reporting.encryptionKey: df7de17dd8eb5d608b8313e7cd0bf05801dd05fc41af5a00e2feb2f88c77312
> xpack.security.encryptionKey: d7ce7def603ab5df23bbfa6412d956667cd7a187b2b9c98d2d3a6621f9cb2503

#### Dione
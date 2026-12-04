# Shadowing an Engineer
> ### **Overview**
> #### _1. Roles & Responsibilities_
> #### _2. Questions Asked_
> #### _3. Notes_
> #### _4. Lingering Questions_

## Roles & Responsibilities
The main roles and responsibilities is to keep the SEIM solutions up and running, and in good health. Monitoring the stack for alerts and ensuring that cluster health is in the green.

## Questions Asked
1. Most complex project that you had to work on? What was learned from it?
   - Zabbix training manual for Zabbix documentation. Experienced gained from learning Zabbix and applying to existing infrastructure to improve it. Dev tools & troubleshooting unique problems occurring in the stack in order to maintain cluster health.
1. Why choose Elastic over other SEIM solutions?
   - Budget; Elastic offers free services. Other free solutions are more aligned for person machines and do not offer the same scalability as Elastic. The documentation for Elastic is rich and well-maintained.

## Notes
- Alerts and research
   - Alert fatigue
   - Can filter alerts to locate issues
   - Needs to be good yet accommodating (a wide spreading net for alerts can hide genuine threats)
- Incidence response plans
- Monitor disk usage & storage
   - Keep in green
- Index policies for storage
   - Hot > Warm > Cold > Delete
- Auxiliary
   - Gitea
   - Mediawiki
   - Ninja
   - Zabbix
- Mediawiki used for documentation
- LC Stack has the same four elements, just like Intern Stack
   - Has more machines for redundancy purposes
- Always learn more, but learn first what you need in order to work and do well
- Infrastructure diagram
- Ansible, Ninja & Gitea for automation
- Custom file streams
   - Custom file integration for Elastic
   - Security purposes
- Automation using Ninja
   - Be mindful of scripts; they can break
- Elastic Nodes
   - Data can be lost if usage is over 80-90%
   - Needs to be below that range and in the green to avoid losing data
   - Monthly scans and reports for alerts
- Kibana spaces
- TPM
- Prevention of incidents
- Proxmox as main way of accessing the VMs
   - Manages VMs, from there manage the files of the VMs
- Less alerts are better for the team due the team being smaller
   - Rule exceptions (what they are for and why)
   - Rules are good for linear processes
- Gitea
   - Self-hosted Github
- Zabbix
   - Cluster management and health when Elastic is down
   - Redundancy
   - Monitor health; never go above 80% storage
- Projects
   - Monday board
   - Student lead
   - Single day, short term and long term projects
- ILMs for policies
- Documentation
   - Step-by-step guides for your future self
   - What did you do and why
- JVM args
   - Elastic & Kibana
   - Too much or too little can cause issues when running

## Lingering Questions
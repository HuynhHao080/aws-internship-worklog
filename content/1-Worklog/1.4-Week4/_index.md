---
title: "Week 4 Worklog"
menuTitle: "Week 4 Worklog"
date: 2026-07-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

## Weekly objectives {#week-4-objectives}

- Learn how to choose an EC2 instance type based on vCPU, memory and application needs.
- Understand the roles of AMIs, user data, IP addresses and security settings when launching EC2.
- Distinguish EBS volumes from snapshots and understand how they relate to EC2.

## Work during the week {#tasks-for-the-week}

| Day | Activity | Start Date | Planned Completion | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Introduction to Amazon EC2** <br> - Review EC2 as a virtual server service and the types of workloads that can run on an instance. <br> - Compare CPU, memory, networking and storage when choosing an instance type. Review T and M as general-purpose families and R as a memory-optimized family. | [20/07/2026](#monday-20072026) | 20/07/2026 | [EC2 and instance types](https://000004.awsfcaj.com/1-introduce/) |
| Tue | **AMIs and EC2 launches** <br> - Review what an AMI contains, including the operating system, launch permissions and the settings for volumes attached at launch. <br> - Read how to launch Amazon Linux 2023. Identify the choices for AMI, instance type, key pair, VPC, subnet and security group. <br> - Review how to check that the instance is running and that its status checks pass. | [21/07/2026](#tuesday-21072026) | 21/07/2026 | [EC2 and AMI overview](https://000004.awsfcaj.com/1-introduce/) <br> [Launch Amazon Linux on EC2](https://000004.awsfcaj.com/4-launchlinuxinstance/4.1-createlinuxinstance/) |
| Thu | **EC2 security and connections** <br> - Read how security groups control inbound and outbound traffic. Review the protocol, port and allowed source for an SSH rule. <br> - Compare the two ways of connecting to Amazon Linux in the lab. MobaXterm uses a public IPv4 address, the `ec2-user` username and a `.pem` key. The PuTTY walkthrough uses PuTTYgen to convert the key to `.ppk`. | [23/07/2026](#thursday-23072026) | 23/07/2026 | [Create a security group for Linux](https://000004.awsfcaj.com/2-prerequiste/2.3-createsecuritygrouplinux/) <br> [Connect to a Linux instance](https://000004.awsfcaj.com/4-launchlinuxinstance/4.2-connectlinuxinstance/) |
| Fri | **Storage with Amazon EBS** <br> - Distinguish an EBS volume attached to EC2 from a snapshot that preserves data at a point in time. Review how snapshots store changes incrementally. <br> - Compare the two options for taking a snapshot. Select a volume to back up one disk or select an instance to back up its attached EBS volumes. <br> - Read how to monitor progress and confirm completion in the snapshots list. | [24/07/2026](#friday-24072026) | 24/07/2026 | [EC2 storage options](https://000004.awsfcaj.com/1-introduce/) <br> [Create and manage EBS snapshots](https://000004.awsfcaj.com/5-amazonec2basic/5.2-createec2snapshot/) |

## Weekly results {#week-4-achievements}

- Wrote down the EC2 launch settings to check, from the AMI and instance type to the subnet and security group.
- Distinguished attached EBS storage from a snapshot used to recover data.

### Daily notes

#### Monday (20/07/2026)

- Compare T instances for light loads, M for balanced loads, and R for memory-intensive applications.
- Read instance choices in terms of application CPU, memory, network, and storage needs.

#### Tuesday (21/07/2026)

- Distinguish the AMI, which supplies the OS baseline, from the instance type, which supplies compute capacity.
- Review the key pair, subnet, and security group, then check instance state and status checks.
- Note how user data can configure the instance at launch.

#### Thursday (23/07/2026)

- Read an SSH rule in terms of permitted source, port, and protocol.
- Identify the address, user name, and key format needed to connect with the chosen tool.

#### Friday (24/07/2026)

- Distinguish the volume attached to an instance from a point-in-time snapshot.
- Review backup scope and check snapshot completion before relying on it for recovery.

### Practice notes

#### Checks when SSH cannot connect

Verify the destination address, SSH username and selected key. Then check the instance state and the security group rule. If the task is to recover data, identify the relevant EBS volume and snapshot timestamp.

#### Example EC2 troubleshooting sequence

Assume the Amazon Linux instance shows Running and SSH still fails. Confirm the destination, the username ec2-user and the key format required by the client. If those match, look at EC2 status checks, the network path and the SSH security group rule. Record health and connectivity separately so that a request for help identifies the step that actually failed.

{{< worklog-navigation >}}

---
title: "Week 6 Worklog"
menuTitle: "Week 6 Worklog"
date: 2026-08-09
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

- Understand how IPv4 address ranges are divided in a VPC and how to read route tables.
- Distinguish public and private subnets and how each connects to the internet.
- Compare security groups with network ACLs and sketch a basic VPC.

### Tasks for the Week:

| Day | Activity | Start Date | Planned Completion | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **IPv4 addressing and CIDR** <br> - Read the `10.0.1.0/24` example to identify a subnet’s address range and check whether it fits within the VPC CIDR. <br> - Use the `/28` example to calculate the usable IPv4 addresses after AWS reserves five. | 03/08/2026 | 03/08/2026 | [Subnets and CIDR](https://000003.awsfcaj.com/1-introduce/1.1-subnets/) |
| Wed | **Subnets and route tables** <br> - Distinguish a public subnet with a direct route to an internet gateway from a private subnet. Identify the Availability Zone of each subnet on a VPC diagram. <br> - Read the **Destination** and **Target** fields in a route table. Distinguish the `local` route from routes that send traffic outside the VPC. | 05/08/2026 | 05/08/2026 | [Subnet types](https://000003.awsfcaj.com/1-introduce/1.1-subnets/) <br> [Route tables](https://000003.awsfcaj.com/1-introduce/1.2-routetable/) |
| Thu | **Internet gateway and NAT gateway** <br> - Trace the IPv4 path from a resource with a public IP address in a public subnet through the internet gateway. <br> - Review the example of a public NAT gateway in a public subnet with an Elastic IP. Identify how a resource in a private subnet initiates an outbound internet connection through that gateway. | 06/08/2026 | 06/08/2026 | [Internet gateway](https://000003.awsfcaj.com/1-introduce/1.3-internetgateway/) <br> [NAT gateway](https://000003.awsfcaj.com/1-introduce/1.4-natgateway/) |
| Fri | **Traffic filtering and VPC diagram** <br> - Compare resource-level security groups with subnet-level network ACLs. Review how security groups allow response traffic automatically and how network ACLs check inbound and outbound traffic separately. <br> - Use the VPC Resource Map as a reference when sketching public and private subnets and their associated route tables. | 07/08/2026 | 07/08/2026 | [Security groups](https://000003.awsfcaj.com/2-firewallinvpc/2.1-securitygroup/) <br> [Network ACLs](https://000003.awsfcaj.com/2-firewallinvpc/2.2-networkacls/) <br> [VPC Resource Map](https://000003.awsfcaj.com/2-firewallinvpc/2.3-vpc-resource-map/) |

### Week 6 Achievements:

#### Monday (03/08/2026)

- Read CIDR notation to find the address range for a subnet within a VPC.
- Account for AWS-reserved IPv4 addresses when estimating usable capacity.

#### Wednesday (05/08/2026)

- Distinguish a public subnet with an Internet Gateway route from a private subnet.
- Read destination and target together to see whether traffic stays in the VPC or leaves it.

#### Thursday (06/08/2026)

- Trace IPv4 traffic from a public subnet through an Internet Gateway.
- Explain how a private subnet initiates outbound connections through a NAT Gateway in a public subnet.

#### Friday (07/08/2026)

- Distinguish stateful security groups from network ACLs that evaluate inbound and outbound traffic separately.
- Use a VPC diagram to locate the subnet and route table when tracing packets.

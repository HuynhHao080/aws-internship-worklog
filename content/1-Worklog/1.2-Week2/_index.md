---
title: "Week 2 Worklog"
menuTitle: "Week 2 Worklog"
date: 2026-07-12
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

## Weekly objectives {#week-2-objectives}

- Compare on-premises infrastructure with cloud computing and distinguish IaaS, PaaS and SaaS.
- Learn about AWS global infrastructure, core service categories and the shared responsibility model.
- Get familiar with the AWS Management Console, Free Tier, billing and account security.

## Work during the week {#tasks-for-the-week}

| Day | Activity | Start Date | Planned Completion | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Cloud computing** <br> - Compare on-premises infrastructure with cloud computing and distinguish the IaaS, PaaS and SaaS service models. | [06/07/2026](#monday-06072026) | 06/07/2026 | [Introduction to cloud computing](https://aws.amazon.com/what-is-cloud-computing/) |
| Tue | **AWS global infrastructure** <br> - Review how Availability Zones within a Region are isolated to limit the impact of a failure in one zone. <br> - Learn how Regions connect through the AWS backbone and why their data and services are usually separate. <br> - Review what edge locations do through three examples in the lesson: CloudFront, AWS WAF and Route 53. | [07/07/2026](#tuesday-07072026) | 07/07/2026 | [AWS global infrastructure](https://000092.awsfcaj.com/1-introduce/) |
| Wed | **AWS service categories** <br> - Identify introductory workshops by category, such as EC2 for compute, S3 for storage, RDS for databases and VPC for networking. <br> - Find the IAM workshop for access management and the CloudWatch workshop for monitoring. | [08/07/2026](#wednesday-08072026) | 08/07/2026 | [Explore AWS services](https://cloudjourney.awsfcaj.com/1-explore/) |
| Thu | **Shared responsibility model** <br> - Study the shared responsibility model and distinguish what AWS is responsible for from what customers need to secure or configure. | [09/07/2026](#thursday-09072026) | 09/07/2026 | [Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/) |
| Fri | **AWS Console and account management** <br> - Review how to access AWS through the Management Console and check the terms of the credit-based Free Tier. <br> - Read how to open Billing and Cost Management, select a monthly budget template and set alert thresholds in AWS Budgets. <br> - Review MFA for the root user and why routine tasks should use a different identity. | [10/07/2026](#friday-10072026) | 10/07/2026 | [AWS account creation and Free Tier](https://000001.awsfcaj.com/1-aws-free-tier-2025-revolution/) <br> [Billing and AWS Budgets](https://000007.awsfcaj.com/1-create-budget/) <br> [Introduction to IAM and MFA](https://000002.awsfcaj.com/1-introduction/) |

## Weekly results {#week-2-achievements}

- Mapped compute, file storage, data storage and networking to a sample web application.
- Used EC2 to identify customer responsibilities, including managing the operating system and access permissions.

**Further reading** · [What is cloud computing?](https://aws.amazon.com/what-is-cloud-computing/) · [Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)

### Daily notes

#### Monday (06/07/2026)

- Use a web application to compare on-premises infrastructure with on-demand resources.
- Distinguish IaaS, PaaS, and SaaS by which parts of the system the user manages.

#### Tuesday (07/07/2026)

- Distinguish a deployment Region from Availability Zones that distribute resources within it.
- Identify how edge locations bring content and traffic handling closer to users.

#### Wednesday (08/07/2026)

- Map EC2 to compute, S3 to files, RDS to relational data, and VPC to networking.
- Identify IAM for access control and CloudWatch for operational monitoring.

#### Thursday (09/07/2026)

- Apply shared responsibility to EC2: AWS protects physical infrastructure and the customer manages the guest OS and access.
- Recognize that the customer’s responsibilities vary with the service.

#### Friday (10/07/2026)

- Review a monthly budget and identify the threshold that triggers a spending alert.
- Review root-account protection and the use of authorized identities for everyday work.

### Practice notes

#### Read the parts of a web application

I separate where the code runs, where files are stored and where application data lives. Then I follow the network path, identify who needs access and locate the logs. I use the same approach for the architecture exercise in [Week 13]({{< relref "/1-Worklog/1.13-Week13" >}}).

#### Example architecture for a small website

In this example, EC2 runs the application, S3 stores images and RDS stores user records. The VPC makes the network boundaries visible. IAM shows who can perform the relevant actions, and CloudWatch is where I would look for application logs. Starting with a question such as “Where does the image go?” makes it easier to read the right part of the diagram.

{{< worklog-navigation >}}

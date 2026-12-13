---
title: "Week 13 Worklog"
menuTitle: "Week 13 Worklog"
date: 2026-09-27
weight: 13
chapter: false
pre: " <b> 1.13. </b> "
---

## Weekly objectives {#week-13-objectives}

- Learn how to describe infrastructure in a reusable CloudFormation template.
- Plan a review of the stack lifecycle and sketch a basic AWS architecture.

## Work during the week {#study-plan-for-the-week}

| Day | **Activity** | Start Date | Planned Completion | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Comparing IaC with manual configuration** <br> - Read the YAML example for provisioning EC2 and list the settings captured in the file. <br> - Compare creating another environment by changing parameters with re-entering settings in the AWS console. <br> - Note how versioning the template makes changes reviewable and agreed configurations repeatable. | [21/09/2026](#monday-21092026) | 21/09/2026 | [Introduction to CloudFormation](https://000037.awsfcaj.com/1-introduce/) <br> [Creating a CloudFormation template](https://000037.awsfcaj.com/3-cloudformationbasic/3.2-createcloudformationtemplate/) |
| Wed | **Reading the CloudFormation template structure** <br> - Mark `Parameters`, `Resources`, and `Outputs` in the EC2 example. Identify inputs, resource declarations, and values exposed by the stack. <br> - Read the `Mappings` example for region-based lookups, then follow a template reference to see how settings connect. <br> - Distinguish the template definition, the managed resources in a stack, and the change set that previews changes. | [23/09/2026](#wednesday-23092026) | 23/09/2026 | [Sample template structure](https://000037.awsfcaj.com/3-cloudformationbasic/3.2-createcloudformationtemplate/) <br> [Region-specific mappings](https://000037.awsfcaj.com/4-cloudformationadvance/4.2-stackset/) |
| Thu | **Planning stack creation, updates, and deletion** <br> - Outline template validation, parameter selection, stack creation, and monitoring in the **Events** tab. <br> - Describe how to check a change set for resource replacements. If an update fails, use Events to identify the failing resource and follow rollback. <br> - Review cleanup and use `DELETE_COMPLETE` to verify stack deletion. | [24/09/2026](#thursday-24092026) | 24/09/2026 | [CloudFormation basics](https://000037.awsfcaj.com/3-cloudformationbasic/) <br> [Stack cleanup](https://000037.awsfcaj.com/5-cleanup/) |
| Fri | **Sketching a review architecture** <br> - Draw a web app on EC2 in a VPC, with relational data in RDS in private subnets and files in S3. <br> - Mark the database connection, IAM permissions for EC2 to reach S3, and the points where CloudWatch receives metrics or logs. <br> - Identify where Lambda could handle an event-driven task and list components suitable for a template. | [25/09/2026](#friday-25092026) | 25/09/2026 | [RDS and subnet group setup](https://000015.awsfcaj.com/4-configure-rds/) <br> [CloudWatch workshop](https://000008.awsfcaj.com/) |

## Weekly results {#week-13-implementation-notes}

- Identified inputs, resources and outputs in the example CloudFormation template.
- Outlined how to preview a change set and identify a failing resource through stack Events.

### Daily notes

#### Monday (21/09/2026)

- Read a YAML template and identify the configuration stored with source code.
- Compare reusing a template for another environment with entering every setting in the Console.

#### Wednesday (23/09/2026)

- Identify the roles of Parameters, Resources, and Outputs.
- Explain when Mappings are useful and how change sets preview changes.

#### Thursday (24/09/2026)

- Outline validation, stack creation, updates, and Events monitoring.
- After a failure, identify the resource and reason and check rollback status before proceeding.

#### Friday (25/09/2026)

- Sketch a web application, a database in private subnets, and S3 file storage.
- Mark where IAM, CloudWatch logs, and event-driven Lambda work fit.

### Practice notes

#### Checks before and after a stack update

Use the change set to read the intended scope, then use Events to follow each affected resource. [Week 14]({{< relref "/1-Worklog/1.14-Week14" >}}) begins the PolicyOS AI design with the user problem and the available document sources.

{{< mermaid >}}
graph TD
  A["Review template and parameters"] --> B["Inspect change set"]
  B --> C["Check which resources may be replaced"]
  C --> D["Follow progress in stack Events"]
  D --> E{"Did a resource fail?"}
  E -->|Yes| F["Read the failure reason and rollback status"]
  E -->|No| G["Check stack status and outputs"]
{{< /mermaid >}}

#### Example review of an EC2 parameter change

If a parameter update affects more resources than expected, I would return to the template and parameter values before proceeding. During an update, I would record any failing resource, its reason and the rollback result. For a successful update, I would compare the outputs and the affected resources with the intended scope. [CloudFormation change set guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html)

{{< worklog-navigation >}}

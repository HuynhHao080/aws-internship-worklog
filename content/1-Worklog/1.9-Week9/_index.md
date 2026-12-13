---
title: "Week 9 Worklog"
menuTitle: "Week 9 Worklog"
date: 2026-08-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

## Weekly objectives {#week-9-objectives}

- Distinguish system monitoring with CloudWatch from activity auditing with CloudTrail.
- Review how to read metrics, configure alarms, and track AWS costs.

## Work during the week {#tasks-for-the-week}

| Day | **Activity** | Start Date | Planned Completion | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Monitoring and audit data** <br> - Map the CloudWatch workshop sections to operational questions: metrics show trends, logs provide details, and events record actions or state changes. <br> - Review how the dashboard puts charts and alarms on one page for monitoring system health. <br> - Use a CPU spike to distinguish performance monitoring from auditing who changed an EC2 configuration. | [24/08/2026](#monday-24082026) | 24/08/2026 | [CloudWatch workshop](https://000008.awsfcaj.com/) |
| Tue | **Reading and comparing EC2 metrics** <br> - In **CloudWatch → Metrics → Classic metrics**, select **EC2 → Per-Instance Metrics** and a one-hour range. Identify the namespace and dimension used to locate the instance. <br> - Compare `CPUUtilization` for instances A and B. Add `EBSWriteBytes` for instance A on a second axis because it uses different units. <br> - Review the dashboard example that places a `mem_used_percent` chart alongside the alarm widget. | [25/08/2026](#tuesday-25082026) | 25/08/2026 | [Viewing EC2 metrics](https://000008.awsfcaj.com/3-cloud-watch-metric/3.1-view-metrics/) <br> [Creating a CloudWatch dashboard](https://000008.awsfcaj.com/6-cloud-watch-dashboard/) |
| Wed | **Log inspection and email alarms** <br> - In **CloudWatch → Logs**, locate the lab log group, open an instance’s log stream, and review the `ssm` filter example. Read the step that sets a seven-day retention period. <br> - Review the `PythonAppErrorCount` alarm configuration: **Sum**, a one-minute period, and a threshold above five errors. <br> - Follow the SNS email confirmation flow and see how the lab verifies the transition from OK to ALARM using simulated errors. | [26/08/2026](#wednesday-26082026) | 26/08/2026 | [Log groups and log streams](https://000008.awsfcaj.com/4-cloud-watch-logs/4.1-logs/) <br> [CloudWatch Alarms and SNS](https://000008.awsfcaj.com/5-cloud-watch-alarm/) |
| Thu | **Tracing management actions in CloudTrail** <br> - Open **Event History** and narrow the search by event or resource name. <br> - Read the API name, timestamp, and caller identity to identify who invoked a management action. <br> - Compare an example resource creation or update event with the application logs reviewed in CloudWatch. | [27/08/2026](#thursday-27082026) | 27/08/2026 | [CloudTrail Event History guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) |
| Fri | **Setting a budget and reviewing costs by service** <br> - Follow **Billing and Cost Management → Budgets → Create budget** and review the monthly **Cost budget** and alert threshold settings. <br> - Review grouping by **Service** in Cost Explorer to identify which service warrants a closer look. <br> - Read the EC2 tag-filtering example to locate resources by project or environment before reviewing usage. | [28/08/2026](#friday-28082026) | 28/08/2026 | [Creating a Cost Budget](https://000007.awsfcaj.com/2-cost-budgets/) <br> [Filtering resources by tag](https://000027.awsfcaj.com/2-using-tags/2.1-using-tags-console/2.1.3-filter-res-by-tag/) |

## Weekly results {#week-9-achievements}

- Distinguished when to use CloudWatch metrics or logs and when to look for a management action in CloudTrail Event History.
- Kept cost alerts separate from the evidence used to investigate an operational issue.

**Further reading** · [CloudTrail Event History](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)

### Daily notes

#### Monday (24/08/2026)

- Distinguish metrics for trends, logs for detail, and events for actions or state changes.
- Use a CPU example to separate monitoring workload behavior from auditing a configuration change.

#### Tuesday (25/08/2026)

- Use namespace and dimensions to identify the intended EC2 instance.
- Compare two CPUUtilization series and check units before adding disk writes to the chart.

#### Wednesday (26/08/2026)

- Locate the log stream by instance and review log retention.
- Explain how the alarm threshold changes state and how an SNS email subscription receives notifications.

#### Thursday (27/08/2026)

- Use Event History to find the event name, time, and caller identity.
- Compare CloudTrail records with application logs when tracing a configuration change.

#### Friday (28/08/2026)

- Review AWS Budgets thresholds and service-level spending in Cost Explorer.
- Use tags to narrow down resources by environment or project.

### Practice notes

#### Choose the right source for an operational question

- **Load changed.** Check the metric for the relevant resource and time window.
- **The application returned an error.** Read the associated log stream.
- **Configuration changed.** Search CloudTrail Event History for the management action.
- **Costs increased.** Review charges by service and use tags to narrow the resource scope.

#### Example CPU increase

I would identify the instance and time window, then compare the metric with application logs and check nearby management events. Events close in time are leads for further investigation. For the email alert exercise, I would also inspect the alarm threshold, SNS action and subscription.

{{< worklog-navigation >}}

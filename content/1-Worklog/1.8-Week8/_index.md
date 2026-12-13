---
title: "Week 8 Worklog"
menuTitle: "Week 8 Worklog"
date: 2026-08-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

## Weekly objectives {#week-8-objectives}

- Compare event-driven tasks on Lambda with applications running on EC2.
- Review Lambda configuration, event sources, and test results.

## Work during the week {#tasks-for-the-week}

| Day | **Activity** | Start Date | Planned Completion | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Serverless and EC2** <br> - Read the EC2 optimization diagram and identify the roles of the schedule, Lambda, and EC2 in starting or stopping an instance. <br> - Compare instances needed only during set hours with servers that must serve traffic around the clock. <br> - Contrast the EC2 instance lifecycle with a Lambda invocation that runs a task on demand. | [17/08/2026](#monday-17082026) | 17/08/2026 | [Optimizing EC2 costs with Lambda](https://000022.awsfcaj.com/) |
| Wed | **AWS Lambda function configuration** <br> - Follow the EC2 stop function setup in the Lambda console: select **Author from scratch**, a Python runtime, and an existing execution role. <br> - Read `lambda_handler(event, context)` to identify where the function receives an event. Locate the role that authorizes EC2 actions. <br> - In the image lab, review **Configuration → Environment variables** to see how `WIDTH`, `HEIGHT`, and `DES_BUCKET` control output. <br> - Review memory and timeout settings to identify the function’s resource and execution limits. | [19/08/2026](#wednesday-19082026) | 19/08/2026 | [Lambda function for stopping EC2](https://000022.awsfcaj.com/5-createlambdafunction/5.1-createlambdafunction-stop/) <br> [Image processing function configuration](https://000078.awsfcaj.com/2-resize-image-function/2-1-create-lambda-function/) |
| Thu | **Lambda event sources** <br> - Review EventBridge Scheduler to identify the schedule and the Lambda function selected as its **Target**. <br> - Follow the image workflow from upload to the source S3 bucket through Lambda processing to the resized image in the destination bucket. <br> - Compare those flows with an API Gateway request that invokes a function and receives an HTTP response. | [20/08/2026](#thursday-20082026) | 20/08/2026 | [EventBridge schedule targeting Lambda](https://000022.awsfcaj.com/5-createlambdafunction/5.1-createlambdafunction-stop/) <br> [Processing images from S3](https://000078.awsfcaj.com/2-resize-image-function/) |
| Fri | **Function test and log review** <br> - Create and save a sample event in Lambda’s **Test** tab, then run it and inspect the handler response. <br> - Review how the lab checks the `instance-start` and `instance-stop` invocations against the resulting EC2 states. <br> - Find the invocation in CloudWatch Logs and review its duration. Identify request count and runtime as inputs to a cost estimate. | [21/08/2026](#friday-21082026) | 21/08/2026 | [Checking Lambda execution results](https://000022.awsfcaj.com/6-testingresults/) |

## Weekly results {#week-8-achievements}

- Followed a Lambda invocation from its event payload through the handler to its result.
- In the EC2 start and stop example, compared CloudWatch logs with the instance state to see which step ran.

### Daily notes

#### Monday (17/08/2026)

- Compare scheduled or event-triggered work with a service that needs an always-running EC2 instance.
- Use the instance start and stop example to see where Lambda handles automation on demand.

#### Wednesday (19/08/2026)

- Identify the runtime and handler that receive an event and the execution role that grants AWS permissions.
- Review how environment variables, memory, and timeout settings affect execution.

#### Thursday (20/08/2026)

- Distinguish when Lambda is invoked by S3, EventBridge scheduling, or an HTTP request through API Gateway.
- Trace an image processing example to identify each step’s input and output.

#### Friday (21/08/2026)

- Compare the test event response with EC2 state in the lab example.
- Read the CloudWatch log to identify the invocation, its duration, and where to look if it fails.

### Practice notes

#### Trace a Lambda invocation in three steps

1. **Input.** Identify the trigger and the event it sends.
2. **Handler.** Review the handler, execution role and timeout.
3. **Outcome.** Compare the response with logs for the same invocation and confirm the state of the affected resource.

#### Example EC2 stop event

For a sample stop event, I identify the target instance and compare its state after the invocation with the handler response and CloudWatch logs. The response shows what the handler returned, the logs show where it ran, and the instance state shows the effect. In a failed case, I would record which of those stages first differed from expectations.

{{< worklog-navigation >}}

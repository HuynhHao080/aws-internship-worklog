---
title: "Monitoring and troubleshooting"
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## Start from the UI symptom

| Symptom | Where to look next |
| --- | --- |
| The PDF is missing or waiting for submission | Check the submission step, filename, status and upload time. |
| The PDF has been pending for too long | Match Dispatcher and Worker logs to the SQS message age. Check the Document DLQ and the lab environment’s EventBridge Recovery schedule. |
| An answer opens the wrong source | Record the PDF, source page, passage and answer mode. Check extracted text before changing the retrieval scope. |
| Another account cannot open a record | Check the test account, authorization and request ID. Redact JWTs, signed URLs and private data from evidence. |

## Pick metrics that answer the operational question

| Question | Evidence to compare |
| --- | --- |
| Is work backing up or did one attempt fail? | Check Document Queue’s `ApproximateAgeOfOldestMessage` alongside Lambda `Errors` and `Throttles`. The SS1 template sets the queue-age alarm above 600 seconds. |
| Did a message reach a dead-letter queue? | Check `ApproximateNumberOfMessagesVisible` on the relevant DLQ. SS1 has a Document DLQ for processing and a Dispatch DLQ for dispatch failures. |
| How is the Worker receiving work? | Under **Lambda → Configuration → Triggers**, check the source queue, mapping status, batch size and `Report batch item failures`. [Worker trigger capture](/aws-internship-worklog/images/policy-assistant/ss1-console/a3-worker-trigger-details.jpg) |
| Does Recovery have a schedule? | Compare the EventBridge schedule and an invocation record. The SS1 template schedules Recovery every minute. A schedule capture establishes configuration. |

When handing over an issue, record the matching time window, PDF state and symptom at the relevant layer. Keep observations tied to the environment where they occurred. [AWS Lambda · SQS event error handling](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html)

## Trace a PDF submission

1. In the UI, check that the PDF was **submitted for processing** and note its current status. If it is still awaiting submission, return to the confirmation step in [Upload a PDF]({{< relref "/5-Workshop/5.5-Exercises/UploadPdf" >}}).
2. If a submitted PDF is still pending, anchor the investigation to its submission time. An authorized operator can compare the document state in DynamoDB, the Dispatcher’s enqueue record and the Worker’s receive record. Use the document ID or request ID where available. Substitute a consistent alias in shared evidence.
3. For a failure before the Worker receives the job, check DynamoDB Streams → Dispatcher and the Dispatch DLQ. If the Worker received the job and then failed or timed out, check its logs, message receives and the Document DLQ. SQS metrics are approximate queue-level counts. For example, `Visible = 0` with `NotVisible > 0` indicates that messages are still in flight. Check the specific PDF status before drawing a conclusion. [SQS CloudWatch metrics](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html)
4. To check Recovery for a stuck job, compare the EventBridge schedule, an actual Recovery Lambda invocation and the state of that job afterward. Record any missing evidence before deciding whether to reprocess it. Keep the sample PDF unchanged and avoid submitting it again to reproduce the symptom.

## Work through the recorded evidence

Use the two captures below and the [SS1 matrix](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv) to answer three questions. You can complete this exercise from the Workshop page.

1. **Which queue is relevant after a Worker failure?** In the SQS capture, identify the source queue, target queue and receive threshold. Use matrix requirement 31 to check observed redrive after a Worker timeout.
2. **What did the alarm do?** In the CloudWatch capture, find the `OK → ALARM` transition and its SNS action. Use requirement 27 to check the mailbox receipt.
3. **Did Recovery handle the intended job?** Use requirement 45 for the scheduled invocation and requirement 32 for the recovered job state. Use aggregate metrics or a configuration screenshot to identify what to inspect next.

## Read two operational captures

![Document Queue dead-letter configuration](/aws-internship-worklog/images/policy-assistant/ss1-console/a4-sqs-redrive.jpg)

The **SS1** SQS capture shows the Document Queue targeting the Document DLQ with a maximum of **three receives**. Runtime evidence records this behavior separately after Worker timeouts.

![SS1 CloudWatch alarm history](/aws-internship-worklog/images/policy-assistant/ss1-console/a8-cloudwatch-alarm-history.jpg)

CloudWatch recorded `OK → ALARM` and ran the SNS action at **19:10:40 UTC on 10 December 2026**. The acceptance record includes separate confirmation from the recipient’s mailbox. [Matrix requirements 27 and 31](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv)

[Next · Costs and cleanup]({{< relref "/5-Workshop/5.7-CostCleanup" >}})

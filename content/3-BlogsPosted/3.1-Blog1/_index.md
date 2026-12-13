---
title: "Lambda can run for 30 minutes. Should a PDF pipeline drop SQS?"
lastmod: 2026-12-13
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

Published December 13, 2026 · [Read the post in AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/posts/2369825047115787)

A user uploads a PDF and wants to know when they can ask a question. If reading the file takes a few minutes, should the browser wait for the result or show the job’s progress? AWS’s announcement of a 30-minute limit for Lambda Event Functions made me revisit that design decision.

## What does the new limit change?

AWS raised the maximum runtime for supported on-demand Lambda Event Function invocations from 15 to 30 minutes. A long document job has more time to finish. When SQS is the event source, raising the function timeout also calls for reviewing the *visibility timeout*, the period during which a message is hidden after a worker receives it. [AWS announcement](https://aws.amazon.com/blogs/compute/announcing-30-minute-timeout-for-on-demand-aws-lambda-event-functions/)

## Which Lambda functions get 30 minutes?

The headline applies to **on-demand Lambda Event Functions**. AWS distinguishes them from Web Functions and MicroVMs. On Lambda Managed Instances, synchronous invocations support 30 minutes, while asynchronous invocations and supported event source mappings can reach 90 minutes. Durable functions have two separate limits to check: the runtime of an invocation and the lifetime of the workflow that saves checkpoints.

![Three Lambda form factors: Event Functions, Web Functions, and MicroVMs](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2026/11/19/ComputeBlog-2833-1.png)

*Figure 1 from the AWS Compute Blog. The runtime limit depends on the function type.*

## Changing the setting and checking dependencies

Timeout is set in Lambda’s **General configuration**, through the AWS CLI, or through the AWS SAM `Timeout` property. The snippet illustrates 1,800 seconds. I would choose an actual timeout based on measured PDF jobs.

```yaml
Properties:
  Timeout: 1800
```

![Lambda console configuration showing a 30-minute timeout](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2026/11/19/ComputeBlog-2833-2.png)

*Figure 2 from the AWS Compute Blog. The setting belongs to the function configuration.*

| Invocation path | What I would check before increasing the timeout |
| --- | --- |
| Synchronous | Timeouts on the browser, API, and intervening services. |
| Lambda asynchronous invocation | Retry policy, event age, and the final error destination. |
| SQS event source mapping | Visibility timeout, duplicate handling, partial batch failures, and the dead-letter queue. |

AWS recommends an SQS visibility timeout of at least six times the function timeout, plus any batch window. A 30-minute function with no batch window therefore implies at least three hours. A longer visibility timeout can also delay the next attempt after a failure, so I would test failure recovery alongside the successful path. [AWS guide to configuring SQS as an event source](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html)

## Tests I would add

I would use sample PDFs of the same type with different page counts, record processing times and failures, and track the age of the oldest message and dead-letter queue traffic. A separate test would deliver the same job twice to check the resulting status and extracted output. At the same arrival rate, doubling the average runtime roughly doubles average concurrency in the estimation model discussed by AWS. [PDF workflow and operational checks]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

## Where does SQS fit in PolicyOS AI?

In the project, a processing job goes through SQS after the application records the document. The worker processes it in the background, while the browser checks when it is ready for questions. If processing fails, worker logs and the dead-letter queue give the operator places to investigate. [PolicyOS AI workshop]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

I would keep SQS for this flow. If PDFs start approaching the runtime limit, I would measure processing time and inspect retries before raising the timeout.

## When Lambda times out halfway through a PDF job

Consider a hypothetical case. The worker extracts text from 20 pages and writes the result to S3. The function times out before updating the document status to **Ready**. The user still sees **Processing**, even though output is present. When the message becomes visible again, the next attempt needs to distinguish a completed document, an incomplete job, and an input that has since been replaced.

In the design I would test, a job is keyed by **document ID and input version**. The worker uses that key when writing output and updates only the matching document version. A late attempt on an older input therefore cannot mark a newer version as ready. An explicit re-upload also needs clear semantics because retrying an existing version and creating a new version produce different document histories.

| Hypothetical failure | What I would check after the next attempt |
| --- | --- |
| The worker stops before producing output | The job can run again and eventually produce output for the correct version. |
| Output exists in S3 but the status update failed | The subsequent attempt safely recovers or recreates the output and updates the status. |
| The same message arrives twice | The user sees one consistent result for the input version. |
| The file fails on successive attempts | The configured dead-letter queue receives the job, with enough evidence to investigate. |

## Choosing a timeout based on measurements

I would record time spent waiting for a worker, time spent extracting text, and time between the result being written and the interface showing **Ready**. The three measurements point to different problems. A growing queue age alongside short run times can indicate that work is arriving faster than workers process it. If extraction slows mainly for scanned PDFs, I would group jobs by document type before changing the timeout for every worker.

Suppose most documents take under a minute and a small subset takes eight minutes. I would first repeat the measurement on the slow group. I could then compare increasing the existing worker’s timeout with routing slow files separately. The trial should track completion rate, user-visible waiting time, and duplicate work. For PolicyOS AI, those are the measurements I would use to validate keeping SQS and choosing a realistic timeout.

## A burst test with two groups of documents

I would divide a sample set into PDFs with a text layer and scanned PDFs. Each group would include short files, longer files, and at least one input the system cannot process. I would submit the files individually first to establish a baseline, then submit a burst to see how slow jobs affect later documents. For each job, I would record upload receipt, worker start, output write, and the visible status change. The same inputs and arrival pattern would be used for both configurations so a change in workload does not obscure the result.

The question is where the delay occurs. If the burst increases queue wait while extraction takes about as long as it did for individual uploads, a longer timeout will not address the main bottleneck. If only a few files run close to the limit, I would look up their job IDs and see whether they are reading scanned pages, waiting on another service, or writing output. The interface may show **Processing** in all three cases.

| Observation from the test | Decision to consider |
| --- | --- |
| Queue wait rises for fast and slow files alike | Review the rate of incoming jobs, worker concurrency, and limits on downstream services. |
| Only scanned files approach the timeout | Try a separate configuration or path for scanned files, then repeat the test. |
| A malformed file keeps returning to the queue | Distinguish transient errors from input errors and check the path to the dead-letter queue. |
| Workers process the same document version more than once | Review job keys, how output is written, and which status updates are allowed. |

## Reading the results through one document’s history

I would include a timeline for one slow document in the report. Each entry would record the job ID, input version, timestamp, and state. For retries, I would add the receive count and the reason observed by the worker. A complete timeline checks the aggregate report. For example, a retry could be counted as two completed documents if the report groups by invocation instead of document version.

I would compare the configuration across both fast and slow groups. If the interface reports readiness sooner but duplicate work or failures increase, I would investigate before calling the change an improvement. Latency, completion rate, and the ability to explain an individual failure all belong in the result.

## What I took back to PolicyOS AI

I kept SQS to separate PDF submission from Worker processing and to trace failed receives. In the separate SS1 acceptance environment, the Worker failure case recorded three Lambda timeouts and the corresponding message in the Document DLQ. That case exercised redrive under the acceptance configuration. The 30-minute limit is the AWS feature discussed in the article. [SS1 matrix, requirement 31](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv).

## References

- Tarun Rai Madan, Dan Slusariuc, Snehil Ameta (November 19, 2026). [30-minute timeout for on-demand Lambda Event Functions](https://aws.amazon.com/blogs/compute/announcing-30-minute-timeout-for-on-demand-aws-lambda-event-functions/).

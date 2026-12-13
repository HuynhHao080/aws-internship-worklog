---
title: "Week 11 Worklog"
menuTitle: "Week 11 Worklog"
date: 2026-09-13
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

## Weekly objectives {#week-11-objectives}

- Read HTTP requests and trace how API Gateway routes them to Lambda.
- Review API access controls and event routing with EventBridge.

## Work during the week {#tasks-for-the-week}

| Day | **Activity** | Start Date | Planned Completion | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Reading HTTP requests and responses** <br> - In the Book Store Postman example, identify the method, the `/books` path, and the stage in the URL. <br> - Compare `GET /books`, `POST /books` with a JSON body, and `DELETE /books/{id}` with the book ID in the URL. <br> - When reading a response, distinguish the HTTP status, headers, and returned data. | [07/09/2026](#monday-07092026) | 07/09/2026 | [Testing the API with Postman](https://000079.awsfcaj.com/5-test-api-by-postman/) |
| Tue | **API Gateway and Lambda integration** <br> - Follow the lab as it adds `GET` and `POST` to `/books` and creates a child `/{id}` resource for `DELETE`. <br> - Match each method to the Lambda function that reads, writes, or deletes data. Compare REST API resources and methods with HTTP API routes. <br> - Review **Deploy API** to the `staging` stage and locate the **Invoke URL** for testing. | [08/09/2026](#tuesday-08092026) | 08/09/2026 | [Creating methods](https://000079.awsfcaj.com/4-config-api-gw/4-1-create-methods/) <br> [CORS and stage deployment](https://000079.awsfcaj.com/4-config-api-gw/4-2-setting-and-cors/) |
| Thu | **API access, CORS, and troubleshooting** <br> - Review **Enable CORS** on `/books` and `/{id}` and check which origins, methods, and headers the browser may use. <br> - Distinguish IAM authorization from API keys for usage tracking and throttling for request-rate limits. <br> - Identify where to validate inputs and how CloudWatch logs can help trace a failed request. | [10/09/2026](#thursday-10092026) | 10/09/2026 | [Configuring CORS](https://000079.awsfcaj.com/4-config-api-gw/4-2-setting-and-cors/) |
| Fri | **Event routing with EventBridge** <br> - Sketch how an event bus receives events, a rule checks the event pattern, and a target handles matching events. <br> - Compare this with the EC2 lab, where EventBridge Scheduler invokes the stop function at a configured time. <br> - Compare conditional routing with SNS distribution to subscribers and SQS buffering for consumers. | [11/09/2026](#friday-11092026) | 11/09/2026 | [Scheduling Lambda with EventBridge](https://000022.awsfcaj.com/5-createlambdafunction/5.1-createlambdafunction-stop/) |
| Sat | **CloudThinker × FCAJ Prove It, Day 02: INVESTIGATE · From Signal to Root Cause** <br> - Participate in the event with Team **HCM15 (Tyrex)** <br> - Investigate an intentionally misconfigured cloud environment and challenge the Agent's initial answer <br> - Develop competing hypotheses, verify claims with evidence, and trace conclusions to their sources <br> - Build an Evidence Table and Causal Graph, then consolidate the findings into an **Incident Report** <br> - Practise the **Agentic Incident Investigator** skill. The team submission scored **93.6/100** | [12/09/2026](#saturday-12092026) | 12/09/2026 | [Event report]({{< relref "/4-EventParticipated/4.1-Event1#day-02--investigate--from-signal-to-root-cause" >}}) <br> [Luma event listing](https://luma.com/fu5qdqnc) |

## Weekly results {#week-11-achievements}

- Traced an API Gateway request from its HTTP method and stage to Lambda, and identified where to inspect CORS or access errors.
- During Investigate, the team checked its hypotheses against evidence and the cause diagram before writing its findings.

### Daily notes

#### Monday (07/09/2026)

- Read the path, method, and JSON body in the Book Store example.
- Compare status code, headers, and body to see how the API receives requests and returns results.

#### Tuesday (08/09/2026)

- Map each HTTP method to a Lambda read, write, or delete operation.
- Identify the stage and invoke URL for the API version under test.

#### Thursday (10/09/2026)

- Distinguish browser CORS settings from authentication and authorization checks.
- Identify where input is validated and where to inspect logs when an API request fails.

#### Friday (11/09/2026)

- Trace an event through an EventBridge bus, rule, and target.
- Compare that flow with SNS distributing copies and SQS holding work for consumers.

#### Saturday (12/09/2026)

- Compare the team’s hypotheses against the Evidence Table and Causal Graph before settling on a root cause.
- Team HCM15 completed the Incident Report and scored 93.6/100 in the INVESTIGATE session.

### Practice notes

#### Connect an observation to a possible cause

For an API failure, record the path, method, stage and status before reviewing the logs. If an event appears to go to the wrong place, check the rule and target. During Prove It, the team kept the evidence next to each hypothesis. [Prove It records]({{< relref "/4-EventParticipated/4.1-Event1" >}})

#### Example browser request to an API

For GET /books, compare the method, path and stage with the exercise URL. Read the HTTP status and response body, then check the integration and its logs if the route matches. If the failure only occurs in the browser, compare the origin with the CORS settings. Record what evidence would confirm each possible cause.

{{< worklog-navigation >}}

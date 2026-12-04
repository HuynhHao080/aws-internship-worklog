---
title: "Workshop"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## PolicyOS AI – An AWS workshop for policy answers with citations

### Overview

A customer wants to know how many days they have to request a warranty return. The answer needs to identify the clause and take the customer to the right page. In this **First Cloud AI Journey (FCAJ)** workshop, you sign in to PolicyOS AI, upload a sample PDF, and follow the document from submission to the highlighted source passage.

**Allow about 20 minutes.** You need a browser, an authorized account, and the one-page sample PDF. Use **Extract sources without AI** for the core exercise. The model call is an extension for participants with spending approval.

**[Start the hands-on workshop]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})** · [Download the sample PDF](/aws-internship-worklog/workshop/policyos-warranty-sample.pdf) · [Open PolicyOS AI](https://djreo5eptvwk5.cloudfront.net/#assistant)

![PolicyOS AI start screen before sign-in](/aws-internship-worklog/images/policy-assistant/fcaj-final-public-start.png)

*The application opens through CloudFront. After authenticating with Cognito, you return to the Policy Assistant screen.*

### Architecture you will work with

| Component | Role in the exercise |
| --- | --- |
| **CloudFront and Amazon S3** | Serve the frontend from a private bucket. The browser uploads the PDF directly to the document bucket using a signed form. |
| **Amazon Cognito, API Gateway, and AWS Lambda** | Authenticate the session, accept requests, and check document permissions. |
| **Amazon DynamoDB, Amazon SQS, and AWS Lambda** | Track document status and pass extraction jobs to a background worker. |
| **Amazon Bedrock and Amazon CloudWatch** | Bedrock helps generate answers in AI mode. CloudWatch provides logs and metrics for investigating failed jobs. |

### Workshop contents

1. [Prepare your account and sample PDF]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop#2-prerequisites" >}})
2. [Follow the architecture from the browser to the worker]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop#3-architecture-and-data-flow" >}})
3. [Upload a PDF and check the extracted text]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop#lab-1--upload-a-pdf-and-check-the-extracted-text" >}})
4. [Ask from the selected PDF and open the source page]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop#lab-2--find-the-clause-and-open-the-cited-page" >}})
5. [Try AI mode and check account access when authorized]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop#lab-3--check-the-model-and-account-permissions" >}})
6. [Troubleshoot, review costs, and clean up practice data]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop#6-monitoring-and-troubleshooting" >}})

### Expected results

| Check | Expected result on the sample PDF |
| --- | --- |
| Upload and processing | The document shows **Ready** and its single page is readable. |
| Warranty return question | The answer extracts **30 days** and cites **page 1**. |
| Open the citation | The interface highlights the relevant passage and lets you read the full page. |
| Overnight shipping question | The application reports insufficient evidence in the selected PDF. |

**Recorded evidence.** On November 27, 2026, an AI query on the public AWS application cited **page 2** of an 11-page policy document. On November 28, the saved answer was reopened to check the highlighted passage and full page. [Review the evidence table]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop#9-verification-evidence" >}})

### Reproduction and handoff

- [Build and test the application source]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop#4-build-and-deploy" >}}) to reproduce the local checks.
- [Review the release handoff]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}}) for dated verification and release records.
- [Open the submission package]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}}) for the proposal, workshop, and technical evidence.
- [Read the FCAJ S3 and VPC endpoint notes](5.1-workshop-overview/) for background on accessing S3 from a private network.

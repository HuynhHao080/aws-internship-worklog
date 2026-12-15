---
title: "Workshop"
lastmod: 2026-12-13
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## PolicyOS AI · From PDF to a cited answer

In this lab, you take the role of a customer at an accessories shop. Upload the sample warranty PDF, ask how long you have to submit a request, then open the page that contains the clause and check the answer against it.

- **Time:** About 20 minutes.
- **Preparation:** A browser, an authorized test account and the [sample warranty PDF](/aws-internship-worklog/workshop/policyos-warranty-sample.pdf).
- **Expected result:** Find the **30-day clause on page 1** in the sample and see an insufficient-evidence response when asking about overnight delivery fees.

[Start with preparation]({{< relref "/5-Workshop/5.2-Preparation" >}}) · [Open public R7-RC2](https://djreo5eptvwk5.cloudfront.net/#assistant)

![Policy Assistant screen before sign-in](/aws-internship-worklog/images/policy-assistant/fcaj-final-public-start.png)

## How to use this Workshop

- **Practice with one PDF:** Start in 5.2, follow 5.5.1 and 5.5.2 in order, then clean up in 5.7. The goal is to open the cited page and check the clause yourself.
- **Understand the deployment:** Read the architecture in 5.3, compare it with deployment checks in 5.4 and follow an operational symptom in 5.6.
- **Present from recorded evidence:** Use 5.8 to select application captures, Console images and results from the correct environment. [Demo video with two original PDFs]({{< relref "/5-Workshop/5.8-Evidence#video-demo-ss1" >}}) · [Demo script]({{< relref "/5-Workshop/5.7-PolicyAssistant/Demo" >}})

## Product recording and figures

- The [30-second AWS acceptance recording](/aws-internship-worklog/workshop/policyos-ss1-demo.webm) shows a citation opening the supporting clause on page 1. The [6-minute, 33-second walkthrough]({{< relref "/5-Workshop/5.8-Evidence#video-demo-ss1" >}}) covers the Samsung and AppleCare+ scenarios in the simulated lab.
- The [architecture diagram and AWS Console captures]({{< relref "/5-Workshop/5.3-Architecture" >}}) show how the services work together. The [AWS Pricing Calculator estimate]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}}) is **USD 4.40 per month** at an assumed 20,000 API requests and 200 OCR pages per month.

## Workshop contents

1. [5.1 PolicyOS AI overview]({{< relref "/5-Workshop/5.7-PolicyAssistant" >}}) — Complete lab, release handover, demo and submission documents.
2. [5.2 Prepare the environment]({{< relref "/5-Workshop/5.2-Preparation" >}}) — Test accounts, the sample PDF and lab modes.
3. [5.3 Architecture and data flow]({{< relref "/5-Workshop/5.3-Architecture" >}}) — Cognito, PDF upload, background processing and citation navigation.
4. [5.4 Build and deploy with AWS SAM]({{< relref "/5-Workshop/5.4-Deployment" >}}) — Build from source, review the Change Set and check the release.
5. [5.5 Hands-on application labs]({{< relref "/5-Workshop/5.5-Exercises" >}}) — Upload a PDF, verify the answer and source, then practice customer and admin workflows.
   - [5.5.1 Upload a PDF and read its text]({{< relref "/5-Workshop/5.5-Exercises/UploadPdf" >}})
   - [5.5.2 Ask and open the cited page]({{< relref "/5-Workshop/5.5-Exercises/Citations" >}})
   - [5.5.3 Check permissions and AI mode]({{< relref "/5-Workshop/5.5-Exercises/Validation" >}})
   - [5.5.4 Rate a saved answer]({{< relref "/5-Workshop/5.5-Exercises/Feedback" >}})
   - [5.5.5 Send a support request]({{< relref "/5-Workshop/5.5-Exercises/Support" >}})
   - [5.5.6 Draft, review and publish a policy]({{< relref "/5-Workshop/5.5-Exercises/Publication" >}})
6. [5.6 Monitoring and troubleshooting]({{< relref "/5-Workshop/5.6-Operations" >}}) — Trace issues through SQS, the Worker, CloudWatch and SNS.
7. [5.7 Costs and cleanup]({{< relref "/5-Workshop/5.7-CostCleanup" >}}) — Estimate assumptions and test data cleanup.
8. [5.8 Results and evidence]({{< relref "/5-Workshop/5.8-Evidence" >}}) — Results by environment and the demo script.

The core lab uses **Extract sources without AI**. You can read the full guide and view its evidence without an AWS account. Sign in or upload files only in an environment approved for the exercise.

[Reference lab on S3 and VPC endpoints](5.1-workshop-overview/)

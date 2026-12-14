---
title: "Proposal"
date: 2026-10-21
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

<link rel="stylesheet" href="/aws-internship-worklog/css/proposal.css">

## 1. Executive summary

**PolicyOS AI** helps customers of an accessories shop look up returns, warranty, delivery and payment terms. Customers can ask about a published shop policy or a PDF owned by their account. The application shows the source so they can check the original clause. Administrators manage published content and handle support requests.

I completed PolicyOS AI as an **individual project**. My work covered the problem definition, AWS architecture, application development, deployment, verification and the bilingual Workshop.

[Open the public application](https://djreo5eptvwk5.cloudfront.net/) · [Open the hands-on Workshop]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

## 2. Problem and scope

A customer asking “Can I still return this item?” can receive the right number and still apply the rule incorrectly if the answer omits the product category, effective date or an exception. When policies span several files and older versions remain available, customers struggle to identify the applicable clause. Staff spend time finding the same terms and explaining them again.

The goal is to put the answer, original clause and source page in one workflow. The application restricts lookup by account permissions and publication status. When the evidence is insufficient, the expected response explains that limitation so the customer can ask staff to help.

| Workflow | Value within the proposed scope |
| --- | --- |
| Document upload and processing | Customers have a private PDF library and can check processing status and source pages. |
| Question answering with citations | Customers select the sources to search and compare the answer with the original clause. |
| Answer feedback | Customers rate answers and administrators review aggregate feedback. |
| Support requests | Customers review what they will share before sending it. Staff can take ownership of a request and hand it over when needed. |
| Policy publication | Administrators draft, review effective dates, publish and unpublish policies. |

The proposal serves **one shop** and uses **sample policies** in the demo. The shop is responsible for order verification, warranty approval, payment and refunds.

## 3. Solution architecture

### 3.1. Architecture diagram

[![PolicyOS AI SS1 architecture showing identity, document processing, question answering and monitoring](/aws-internship-worklog/images/2-Proposal/policyos-ai-ss1-architecture.png)](/aws-internship-worklog/images/2-Proposal/policyos-ai-ss1-architecture.png)

The **SS1 diagram in the submission** specifies **56 API routes**, of which **55 require JWT authentication**. Select the image to open it at full size. The results section records public R7-RC2 and the separate SS1 acceptance environment.

### 3.2. Service layers

| System area | Design and rationale |
| --- | --- |
| Frontend and identity | CloudFront serves the frontend from a private S3 bucket through OAC. Cognito handles sign-in. API Gateway validates the JWT, and the API Lambda checks permissions and ownership. |
| PDF upload and processing | The browser uploads directly to S3 using a time-limited signed form. The API verifies the object version and records metadata in DynamoDB. DynamoDB Streams invokes the Dispatcher, which sends work to SQS for the Worker. This lets the upload complete separately from document processing. |
| Text extraction and answering | The Worker uses the PDF Parser to read the text layer. Eligible scanned files can fall back to Textract. The API ranks excerpts by keyword within authorized sources, calls Global Claude Haiku 5.5 through Amazon Bedrock and validates citations before saving. |
| Recovery and monitoring | In SS1, two dead-letter queues separate document processing and dispatch failures. EventBridge invokes Recovery every minute. CloudWatch records logs, metrics and alarms with SNS notifications. AWS SAM defines the deployable infrastructure. |

### 3.3. PDF workflow from upload to citation

1. The customer signs in, requests an upload session and sends the file to the private document bucket.
2. The API verifies the S3 version, saves metadata and starts the background processing workflow. The Worker reads the exact version, extracts text by page and updates the document status.
3. The customer selects the PDF and asks a question. A supported answer points to the original clause and page. When a customer opens the source, the API checks document access again.

### 3.4. Design decisions

- **Separate upload from processing.** Direct upload to S3 lets the API manage upload sessions and check access without receiving the entire PDF. SQS holds work for the Worker and makes failed jobs easier to trace. Recording the S3 version with each job keeps processing tied to the submitted file, even after another upload uses the same key.
- **Retrieve excerpts before generating an answer.** Keyword ranking makes it possible to inspect the passages supplied to the model. When the wording differs from the source or the context is incomplete, acceptance checks cover abstention and the separate attribution of conflicting clauses.
- **Separate document storage from inference routing.** The application's backend and primary document storage are in Singapore. Bedrock's Global inference profile may process a request in another supported AWS Region. The demo uses synthetic data. The shop would need to review its data requirements before using customer PDFs. [Amazon Bedrock cross-Region inference](https://docs.aws.amazon.com/bedrock/latest/userguide/global-cross-region-inference.html).

## 4. Implementation plan and milestones

| Milestone | Recorded work and outcome |
| --- | --- |
| October 2026 | Defined the scope, mapped the document workflow and designed access tests. The AI Pilot checked one cited answer on AWS TEST. [Design worklog]({{< relref "/1-Worklog/1.14-Week14" >}}) · [AI Pilot worklog]({{< relref "/1-Worklog/1.17-Week17" >}}) |
| November 2026 | Refined policy publication, checked effective dates and ran R3 staging checks. Verified one source-page navigation case on the public release. [Citation worklog]({{< relref "/1-Worklog/1.22-Week22" >}}) |
| **30 November 2026** | I submitted the PolicyOS AI architecture diagram as XML. |
| **8 December 2026** | Handed over public R7-RC2 within the scope verified for that release. |
| **10–11 December 2026** | Completed the SS1 acceptance cases in a separate environment and recorded the results in the requirements matrix. [Handover worklog]({{< relref "/1-Worklog/1.24-Week24" >}}) |
| **15 December 2026** | Final deadline for the internship documentation and required links. |

## 5. Cost estimate

The 30-day estimate models the serverless design in Singapore. The baseline is **USD 7.10 per month** and the higher-use scenario is **USD 11.97 per month**, before discounts and taxes.

### 5.1. Assumed usage over 30 days

| Input | Baseline | Higher use |
| --- | ---: | ---: |
| Active users | 50 | 150 |
| PDF uploads | 100 | 300 |
| OCR pages | 200 | 600 |
| Questions using AI | 1,000 | 2,000 |
| Tokens per question | 8,000 input, 900 output | 8,000 input, 900 output |

### 5.2. Estimated cost by service

| Cost group | Baseline | Higher use |
| --- | ---: | ---: |
| Bedrock token usage | USD 1.25 | USD 2.50 |
| Textract OCR pages | USD 0.30 | USD 0.90 |
| Other services in the estimate | USD 5.55 | USD 8.57 |
| **Monthly total** | **USD 7.10** | **USD 11.97** |

At baseline, 1,000 questions use **8 million input tokens** and **0.9 million output tokens**, estimated at **USD 1.25** for Bedrock. Textract costs an estimated **USD 0.30** for **200 OCR pages**. The remaining estimate covers the API, background processing, queues, storage, CloudFront and monitoring. In operation, I would track OCR pages, tokens, logs and S3 object versions against the estimate. AWS Budgets provides cost alerts. [Detailed cost estimate]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}})

## 6. Risks and mitigations

| Risk | Mitigation |
| --- | --- |
| The citation opens the right page but the answer applies the wrong rule | Check the clause, exceptions and scope. Test supported answers, insufficient evidence and conflicting sources. |
| One account accesses another customer's PDF | Enforce ownership in the API and use paired requests from two accounts against the same document. |
| The wrong object version is processed or a job stalls | Record the S3 version with the job, track its state and verify recovery and both dead-letter queues in the acceptance environment. |
| Customers rely on a sample policy | Have the shop approve actual terms, dates and consent text before offering the workflow to customers. |
| Scanned documents increase operating costs | Track OCR pages, model requests and logs. Review the estimate before increasing workload. |

## 7. Acceptance criteria and results

### 7.1. Acceptance checks for each workflow

| Workflow | What to verify |
| --- | --- |
| PDF upload and processing | The stored version matches the submitted file. After processing, the user can open the correct document, page and extracted text. |
| Question answering with citations | The answer matches the clause and links to the correct document, page and version. A different account cannot open the private source. Insufficient evidence receives an appropriate refusal. |
| Answer feedback | Feedback is saved against the intended answer and appears in the aggregate results. |
| Support requests | The request is created after consent. Staff can see the information shared through that request. |
| Policy publication | Saving a draft leaves customer search results unchanged. Once published, a policy is eligible only during its effective period. |

**Example from SS1 acceptance.** In the original F1 case, **30 days** was a condition about the invoice. When asked for the claim submission deadline, the application reported insufficient evidence because the source gave no filing deadline. A separate control PDF explicitly set a 30-day deadline. The application answered from that clause and cited the relevant excerpt on page 1.

[Watch the F1, sample PDF and C1 comparison in the demo]({{< relref "/5-Workshop/5.8-Evidence#tu-kiem-dan-nguon" >}}).

### 7.2. Results by environment

| Environment | Recorded outcome |
| --- | --- |
| **Public R7-RC2** | The handover records **57 routes, 56 JWT-protected routes** and **60/63** on the strict SS1 conformance comparison. [R7-RC2 deployment record](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/DEPLOYMENT.md) |
| **Separate SS1 acceptance environment** | The record shows **63/63 requirements passed**, with **56 routes**, **55 JWT-protected routes** and five business workflows. This result is tied to acceptance commit [8d52458](https://github.com/HuynhHao080/aws-policy-assistant/commit/8d52458ca378d666d7d89ccf3c9820a2082e19f8). [63-requirement acceptance matrix](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv) |

**Public release scope.** These numbers identify individual requirements in the [SS1 acceptance matrix](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv).

- **Requirement 09 · API routes.** The public release retains a route alias for compatibility and has 57 routes. SS1 specifies 56.
- **Requirement 10 · Answer and source.** The public evidence did not cover every required case for checking that the cited clause supports the answer and comes from the correct source.
- **Requirement 31 · Dead-letter queue.** The public record did not verify that SQS moves a failed document job to the Document DLQ after three receives.

R7-RC2 evidence covers the guest UI and the /health response. Authenticated browser and ordinary PDF upload checks were recorded separately in SS1 acceptance. [Testing scope by release](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TESTING.md).

**SS1 evidence.** I recorded Cognito OTP verification, citation navigation in Chromium and receipt of a CloudWatch → SNS alert email on the acceptance stack. The answer and OCR results are tied to the documented fixtures and criteria. Before shop use, I would repeat the evaluation with approved policies and representative documents.

**Offline verification.** The test ledger records 139/139 frontend checks and 86/86 conflict and OCR checks in the fixture-backed run. Those local runs have a separate scope from the AWS acceptance matrix. [Consolidated test ledger](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/CONSOLIDATED-TEST-LEDGER.md).

[See the acceptance milestones and commit in the Worklog]({{< relref "/1-Worklog/1.24-Week24" >}}).

## 8. Handover materials

- [PolicyOS AI Workshop]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) walks through a PDF case and checking the answer against the source.
- [Submission and presentation guide]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}}) lists the documentation, demo steps and links.
- The [detailed November design]({{< relref "/2-Proposal/CurrentSolution" >}}) and [proposal history]({{< relref "/2-Proposal/History" >}}) preserve the decisions and evidence recorded at each stage.

<details>
<summary>Release records</summary>

<!-- policy-assistant-managed:begin -->
[Release-by-release records]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}})
<!-- policy-assistant-managed:end -->

</details>

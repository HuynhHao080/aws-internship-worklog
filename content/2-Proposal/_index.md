---
title: "Proposal"
date: 2026-10-21
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# PolicyOS AI — Policy lookup assistant for an accessories shop

## 1. Executive summary

PolicyOS AI helps customers look up return, warranty, shipping, and payment terms. Answers include a policy or PDF excerpt so customers can check the source. Administrators can draft and publish policies and handle support requests.

[Open PolicyOS AI](https://djreo5eptvwk5.cloudfront.net/) · [Read the final workshop]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

### 1.1. Project goals

- **Customers** Get an answer, the cited excerpt, and a link to its source in one place. They can open the original page to check eligibility and exceptions.
- **Administrators** Prepare private drafts, compare changes with the current publication, and control effective dates. When a question requires order verification, staff receive a request the customer has reviewed before sending.
- **Operators** Follow errors, document status, and usage at each step so they can determine whether to inspect the interface, API, queue, or AI service.

## 2. Problem and scope

The shop receives recurring questions such as how long returns are accepted and which warranty conditions apply. Customers need the relevant clause to check an answer and avoid relying on outdated terms.

| User | Need | Application workflow |
| --- | --- | --- |
| Customer | Find an answer and check its basis | Choose published shop policies or an account-owned PDF, then open the excerpt and source page. Send a support request when staff verification is needed. |
| Administrator | Manage content and customer support | Draft, publish, or archive policies, set effective dates, and track support requests. |

The scope covers one shop. Staff handle order verification, warranty approval, and refund processing.

### 2.1. Use cases

1. **Look up a shop policy.** A customer asks how long returns are accepted. The app selects from published policies in effect and displays the clause for verification.
2. **Ask about a private PDF.** The customer uploads a document to their library, waits for processing, and selects **Selected PDF only**. They can open a citation to see the page and excerpt.
3. **Update a policy.** An administrator drafts the changes and checks the effective start and end dates. A published policy enters retrieval during its effective period. If an older version is needed, the administrator restores it to a draft for review.
4. **Request staff assistance.** When order status or a product fault needs verification, the customer reviews the request and consents to send it. Staff can take ownership, reply, or hand it over.

### 2.2. Assumptions and exclusions

The design serves one shop. The person responsible for policy content needs to approve the material used for presentation. The handover covers documents, policy lookup, and in-app support. Order synchronization, payments, warranty decisions, and automatic refunds are outside the scope.

## 3. Solution architecture

### 3.1. Architecture diagram

*Place for the PolicyOS AI architecture diagram.*

### 3.2. Service layers

| Workflow | Services and responsibilities |
| --- | --- |
| Open the application and sign in | CloudFront serves the frontend from a private S3 bucket through OAC. Cognito handles sign-in, API Gateway validates JWTs, and Lambda checks application permissions. |
| Upload and process a PDF | The browser uploads directly to S3 using a presigned form. DynamoDB tracks the document and version. SQS delivers work to a Lambda worker. Textract supports text extraction for eligible scans. |
| Answer with citations | The application ranks excerpts by keywords within the selected scope. In AI mode, Amazon Bedrock generates an answer from the selected excerpts. The application verifies cited sources before saving and links to the relevant PDF page. |
| Monitor and recover | CloudWatch records logs and metrics. SQS dead-letter queues retain work for investigation. EventBridge schedules checks for stalled work. |

### 3.3. PDF workflow from upload to citation

1. **Create an upload session.** The browser requests a session. Lambda associates it with the signed-in account and returns a signed upload form. The browser sends the PDF to the private document bucket.
2. **Confirm the version.** After the upload, the browser submits the file for processing. The API records the S3 object version and document status in DynamoDB. DynamoDB Streams sends the change to a dispatcher, which queues the work in SQS.
3. **Process in the background.** The worker reads the recorded version, extracts text by page, and saves the result for the library. Eligible scans can use Textract. Persistent failures go to a dead-letter queue, and an EventBridge schedule checks for stalled work.
4. **Select sources and answer.** The customer chooses shop policies, private PDFs, or both. The app ranks matching excerpts within the selected scope. In AI mode, Bedrock generates an answer from those excerpts. The API verifies the citations before saving, and opening a PDF citation checks account access before displaying the page.

### 3.4. Deployment and operations

AWS SAM describes application infrastructure so the template and Lambda builds can be checked with the source. Release records compare frontend files and Lambda packages before updating the public app. The public and R3 staging environments use separate stacks. The backend and storage run in Singapore. Workshop evidence records one Bedrock Global inference invocation processed outside Singapore. [Deployment and testing guide]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

## 4. Security and acceptance criteria

- **PDF access** Check that a different account is denied access to a private document. The backend checks the JWT identity against the stored owner.
- **Eligible policy sources** Check that lookup uses published policies that are in effect. Administrators can review a separate draft before publishing it.
- **Verifiable answers** Check the clause, excerpt, and page number. When the source lacks an answer, the application should report insufficient evidence.

On **27 November 2026**, one AI answer on the public app cited **page 2** of an 11-page policy PDF correctly. On 28 November, reopening the saved answer displayed the highlighted excerpt and the full source page. [Verification record]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

### 4.1. Acceptance cases and expected results

| Check | Expected result | Reference |
| --- | --- | --- |
| Sign-in and API | Sign-in returns the user to the app. The account endpoint returns `401` without a session. | Connection check in the workshop. |
| Document isolation | Account A can open its PDF. Account B cannot see it in the library or access it directly. | Ownership tests exist. Repeat with two authorized accounts on the public app. |
| Selected source scope | Selected-PDF mode only uses that document. An out-of-scope question reports insufficient evidence. | Sample PDF and extract-only workshop exercise. |
| Effective policy dates | Drafts, expired policies, and policies with future start dates are excluded from retrieval. | [Policy validity record]({{< relref "/5-Workshop/5.7-PolicyAssistant/PolicyValidity" >}}). |
| Citations and history | Page and excerpt match the source. Reopening a saved answer still opens its source. | November 27–28 verification. |

The November 28–29 record lists **490 passing Python tests and 123 passing frontend tests locally**. SAM built all six functions. Eleven live cases were skipped in that run.

## 5. Cost estimate

The documented estimate is **USD 7.10/month at baseline usage** and **USD 11.97/month at higher usage** under 30-day assumptions before credits and tax. Inputs include users, questions, tokens, OCR pages, and storage. The planning threshold is **USD 50/month**. The 29 November record shows an account-wide alert budget of **USD 100/month**. [Cost model and assumptions]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}})

### 5.1. Cost assumptions

| Input over 30 days | Baseline | Higher usage |
| --- | ---: | ---: |
| Monthly active users | 50 | 150 |
| PDF uploads | 100 | 300 |
| OCR pages | 200 | 600 |
| Questions using AI | 1,000 | 2,000 |
| Tokens per question | 8,000 input / 900 output | 8,000 input / 900 output |

The estimate also includes API calls, background Lambda work, queues, S3 files and versions, DynamoDB, CloudFront, logs, and alerts. Compare actual OCR volume, model calls, and log storage against these assumptions once usage data is available. Budget alerts can arrive after charges accrue.

## 6. Handover and risks

| Deliverable | Contents |
| --- | --- |
| Application and source | Public application, reproduction instructions, and verification records scoped to each release. |
| Bilingual workshop | Exercises for uploading a PDF, asking a question, opening a citation, checking access, and handling errors. |
| Acceptance records | Test reports, PDF citation evidence with private details removed, and the cost estimate. |

Before serving customers, the shop needs to approve its policy content and verify open operational cases, including scanned PDFs and document isolation between two accounts on the public app.

### 6.1. Project and submission milestones

| Milestone | Work recorded or scheduled |
| --- | --- |
| October 2026 | Defined scope, sign-in, document ownership, and PDF processing. Accepted one AI Pilot sample question and updated the admin draft and publishing workflow. |
| Early November 2026 | Reviewed CloudFront releases, tested policy effective dates, and reviewed support, draft restoration, and follow-up questions. |
| November 25–29, 2026 | Checked R3 staging, recorded public-app PDF citation evidence, and compiled the bilingual workshop. |
| November 30, 2026 | Submission deadline. Check the worklog, workshop, diagram, estimate, and evidence before submitting. |

### 6.2. Risks and mitigations

| Risk | Handling |
| --- | --- |
| A source changes or lacks evidence | Limit retrieval to the selected scope, recheck citations before saving, and report insufficient evidence where needed. |
| PDF processing stalls or fails | Show document status, check the stored S3 version, and inspect failed queue items to locate the stalled step. |
| Two administrators edit at once | Reject stale writes using revision checks and reload the current draft before saving again. |
| More users or scanned PDFs increase costs | Review usage and budget alerts before expanding the scope. |

[Submission package]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}}) · [Detailed design notes]({{< relref "/2-Proposal/CurrentSolution" >}}) · [Proposal history]({{< relref "/2-Proposal/History" >}})

<details>
<summary>Release synchronization notes</summary>

<!-- policy-assistant-managed:begin -->
[Release records]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}})
<!-- policy-assistant-managed:end -->

</details>

---
title: "Final workshop — PDF to cited answer"
date: 2026-11-29
weight: 1
menuTitle: "Hands-on workshop"
pre: " <b> 5.1.1. </b> "
---

{{< project-navigation >}}

**Choose how to follow the workshop.** For a walkthrough with saved evidence, use the [demo script]({{< relref "/5-Workshop/5.7-PolicyAssistant/Demo" >}}) and the evidence in section 9. Use a browser, the sample PDF and an approved test account for the hands-on steps. Public R7-RC2 and the separate SS1 acceptance environment have their own verification records.

## 1. Overview

**Allow about 20 minutes.** You will act as a customer of an accessories shop, upload a warranty policy and answer a question by finding the relevant clause in the PDF. By the end, you can show the clause and page, confirm which document was searched, and explain what the app does when it cannot find support for an answer.

[Open the public Policy Assistant](https://djreo5eptvwk5.cloudfront.net/#assistant) · [View the application source](https://github.com/HuynhHao080/aws-policy-assistant)

![Policy Assistant before sign-in](/aws-internship-worklog/images/policy-assistant/fcaj-final-public-start.png)

This saved capture shows the public guest screen. In the approved lab environment, **Đăng nhập / Đăng ký** opens Cognito. After returning to the app, open **My documents** to check the session and confirm the correct test account.

### Exercise map

| Stage | What you do | What to record |
| --- | --- | --- |
| 1 · Document | Sign in, upload the sample policy, and check the extracted text. | Filename, processing status, and page count. |
| 2 · Lookup | Ask a question covered by the PDF and another outside its scope. | Matching clause, citation page, and missing-evidence response. |
| 3 · Source inspection | Open the highlight and read the full page for context. | The matching sentence and the page you actually opened. |
| Extension · AI and access | Use authorized accounts and run one independent AI question if spending is approved. | Answer mode, time, and observed outcome. |

You can demonstrate the core flow after completing the lookup stage. Read the evidence table against the document and environment recorded in each row.

## 2. Prerequisites

- Use a browser and an account authorized for the application. The main exercise uses a standard account. The role check requires two authorized accounts.
- [Download the one-page sample warranty policy](/aws-internship-worklog/workshop/policyos-warranty-sample.pdf). This is a fictional policy written in English. Use this file to check the **30-day clause on page 1**. Verify the download against the [checksum in the preparation chapter]({{< relref "/5-Workshop/5.2-Preparation" >}}) if needed.
- Select **Trích nguồn không dùng AI** before submitting a question to skip the model call. Uploading and processing PDFs still use AWS resources. For a presentation, you can open an authorized saved answer or use the evidence in section 9.

## 3. Architecture and data flow

[![PolicyOS AI SS1 architecture diagram](/aws-internship-worklog/images/2-Proposal/policyos-ai-ss1-architecture.png)](/aws-internship-worklog/images/2-Proposal/policyos-ai-ss1-architecture.png)

*SS1 architecture at acceptance. Select the image to view it at full size.*

| Step | What to follow |
|---|---|
| Open and sign in | CloudFront reads the private frontend S3 origin through Origin Access Control (OAC). Cognito handles login. API Gateway validates JWTs, and Lambda checks the account's role and ownership. |
| Upload from the web app | `POST /documents/upload-session` returns a presigned form. The browser uploads directly to the private versioned S3 document bucket, then calls the existing `POST /documents/submit` route to queue processing. |
| Source and version binding | R7-RC2 retains `/documents/submit-versioned` as a compatibility route. SS1 keeps `/documents/submit` as its document submission route. In SS1, the API records the object's version, checks integrity and the Worker processes the recorded version. |
| Process | DynamoDB Streams sends metadata changes to the dispatcher, which queues work in SQS. The worker calls an isolated PDF parser and can use Textract for eligible scans. The worker stores the PDF and extracted text in S3. EventBridge invokes a recovery Lambda every minute to check for stalled work. |
| Ask and cite | The app ranks passages in the selected scope. In AI mode, Lambda sends selected passages to Bedrock and validates the citations before saving the answer. Open a citation to read the PDF page your account is authorized to see. |
| Observe | CloudWatch collects logs and metrics, and SNS carries alerts. The dispatcher and worker flows have separate dead-letter queues so operators can tell dispatch failures from processing failures. |

The 8 December 2026 deployment record gives public R7-RC2 in `ap-southeast-1` **57 routes and 56 JWT-protected routes**, with all 68 resource identities preserved. The separate SS1 acceptance environment used commit `8d52458`, with **56 routes and 55 JWT-protected routes**. Only `GET /health` is public. [Deployment records for both environments](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/DEPLOYMENT.md)

{{% notice warning %}}
**Bedrock can process requests outside Singapore.** The app calls `global.anthropic.claude-haiku-5-5` from Singapore. CloudTrail Event History recorded `inferenceRegion = eu-west-1` for one application `Converse` call at **18:30:32 ICT on 27 November 2026**. The global profile can select a commercial AWS Region that supports the model for each request. [AWS cross-Region inference documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html).
{{% /notice %}}

### AWS Console evidence for SS1

These redacted captures come from the SS1 acceptance environment in Singapore.

[![API Gateway JWT authorization for POST documents submit](/aws-internship-worklog/images/policy-assistant/ss1-console/a2-api-jwt.jpg)](/aws-internship-worklog/images/policy-assistant/ss1-console/a2-api-jwt.jpg)

**API Gateway → Authorization.** `POST /documents/submit` uses a JWT authorizer. The API Lambda checks document ownership.

[![Document Queue dead-letter configuration with a maximum of three receives](/aws-internship-worklog/images/policy-assistant/ss1-console/a4-sqs-redrive.jpg)](/aws-internship-worklog/images/policy-assistant/ss1-console/a4-sqs-redrive.jpg)

**Amazon SQS → Dead-letter queue.** The Document Queue points to the Document DLQ with `Maximum receives = 3`. SS1 acceptance tested message transfer after Worker timeouts separately.

[![CloudWatch alarm history showing the state change and action](/aws-internship-worklog/images/policy-assistant/ss1-console/a8-cloudwatch-alarm-history.jpg)](/aws-internship-worklog/images/policy-assistant/ss1-console/a8-cloudwatch-alarm-history.jpg)

**CloudWatch → Alarms → History.** The history shows `OK → ALARM` and a successful SNS action at **19:10:40 UTC on 10 December 2026**. The acceptance record correlates that action with separate confirmation from the recipient's mailbox. [SS1 matrix, requirements 27 and 31](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv)

### Follow one PDF through the services

```text
Browser → API Gateway + Lambda → receive a signed upload form
Browser → document bucket in S3 → confirm the file through the API
DynamoDB Streams → dispatcher → SQS → extraction worker
Worker → save output to S3 and update document status
Question → selected PDF scope → source passage → open cited page
```

A successful browser upload means S3 received the file. The **Ready** state comes later, when background processing has finished and the interface can read the text. If a PDF appears in the library but cannot be used in a question, check its status and the selected scope first.

When opening a citation, check the document as well as the page. Two files can both have a page 1, so the number is only useful with the correct filename. Opening the full page also gives you the surrounding conditions, which can appear just after the sentence containing the answer.

## 4. Build and deploy

Use an approved environment for the browser lab. The steps below are for readers reproducing the build or deploying to an approved lab account.

1. Start from a reviewed source snapshot. Keep its SHA-256 and the intended stack, account, region, parameter set and artifact versions in the release record.
2. Install Python 3.12, Node.js and AWS SAM CLI. Put Python 3.12 first on `PATH` in the PowerShell session. Run the commands in order from the application root and resolve any error before continuing.

   ```powershell
   py -3.12 -m venv .venv
   & ./.venv/Scripts/python.exe -m pip install -r policy_assistant/requirements.txt -r tests/requirements.txt
   Remove-Item Env:AWS_SAM_STACK_NAME, Env:POLICY_ASSISTANT_ID_TOKEN -ErrorAction SilentlyContinue
   $env:AWS_EC2_METADATA_DISABLED = 'true'
   & ./.venv/Scripts/python.exe -m pytest tests -q
   npm ci --prefix frontend --ignore-scripts
   npm run build --prefix frontend
   npm test --prefix frontend
   sam build --template-file template.yaml
   sam validate --lint --region ap-southeast-1
   ```

3. To review or reproduce deployment, follow [section 5.4]({{< relref "/5-Workshop/5.4-Deployment" >}}). It shows where the build outputs go, which Change Set details to compare, and how to configure the API, Cognito and frontend from the same lab stack. Check the guest screen and `/health` before running authenticated cases.
4. Use Hugo 0.167.0 in the separate worklog checkout. Run `hugo server` to preview the documentation locally.

[Source reproduction guide at the recorded revision](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/reproducibility/README.md)

## 5. Exercises and checkpoints

The hosted interface uses Vietnamese button labels.

### Lab 1 · Upload a PDF and check the extracted text

1. Open the app, select **Đăng nhập / Đăng ký** (Sign in / Sign up), and sign in. Confirm that you return to **Trợ lý chính sách** (Policy Assistant) with your session active.
2. Open **Tài liệu của tôi** (My documents), select `policyos-warranty-sample.pdf`, and choose **Tải lên và xử lý** (Upload and process).
3. Watch the status in the library. If the display has not updated, choose **Làm mới** (Refresh). If the status is **Chờ gửi xử lý** (Waiting for submission), choose **Gửi xử lý** (Submit for processing) on the document row.
4. When the document shows **Sẵn sàng** (Ready), choose **Xem văn bản** (View text). Check that it has one page and contains “Warranty returns are accepted within 30 days.”

**Pass when** the document is in your account, shows **Sẵn sàng**, and contains the expected clause on page 1.

### Lab 2 · Find the clause and open the cited page

1. On the uploaded PDF row, choose **Hỏi từ PDF này** (Ask from this PDF). Confirm that the scope is **Chỉ PDF đã chọn** (Selected PDFs only) and that only this PDF is selected.
2. Select **Trích nguồn không dùng AI** (Extract from sources without AI). Enter “How many days are allowed for warranty returns?” and choose **Gửi câu hỏi** (Submit question).
3. Find **30 days** in the excerpt and open the citation for page 1. In **Văn bản PDF** (PDF text), check that the matching sentence is bold and highlighted in yellow. Open **Toàn bộ đoạn trích** (Full excerpt) if the excerpt is shortened, then open **Toàn bộ văn bản trang** (Full page text) to read it in context.
4. Keep the same PDF selected and ask “What is the delivery fee for overnight shipping?”. The sample page only covers warranty returns. The result should say there is insufficient evidence for a delivery fee.

**Pass when** the answer, page number and quoted sentence match the PDF, and the second result gives no delivery fee. Answers in extraction mode are kept in the current session.

### Check the result at three points

1. **Extracted text.** In **Tài liệu của tôi**, open the extracted text and look for **30 days**. If the sentence is missing, check the input before asking again.
2. **Scope.** In **Trợ lý chính sách**, confirm the filename and **Chỉ PDF đã chọn**. Record the answer mode so you can repeat the same conditions.
3. **Citation.** Read the answer and open the cited page. Check the file, page, and passage. If the passage is shortened on screen, expand the full page for context.

| Exercise case | Expected outcome | What to record as a failure |
| --- | --- | --- |
| Ask the warranty deadline on the sample PDF | The answer finds **30 days** and opens **page 1**. | Wrong deadline, file or page, or a citation that fails to open. |
| Ask about overnight delivery fees in the same PDF | The answer reports insufficient evidence. | The answer supplies a fee even though delivery is outside the document’s scope. |
| Reopen a saved AI answer when authorized | The cited passage still opens. | The saved answer loads but its cited page or passage does not match. |

Summarize the result in one sentence before marking it as passed. For the sample PDF, the conclusion should state **30 days** and reference **page 1**. Use the English questions above with the English sample policy.

### Lab 3 · Check the model and account permissions

- **AI with approval for usage charges.** Return to **Tài liệu của tôi**, then choose **Hỏi từ PDF này** again to start an independent question. The project owner clears **Trích nguồn không dùng AI**, submits one warranty question, and checks for **30 days** with a citation to page 1. Reopen the result in **Lịch sử hỏi đáp** (Answer history) to check the citation without another model call. If the connection drops after submission, check history before resending.
- **Permissions with two authorized accounts.** Use separate browser profiles. Account A verifies its PDF in its library. Account B verifies that A's PDF does not appear in B's library. A standard account sees its permitted customer controls. If an assigned staff account is available, open its existing **Quản trị** (Administration) view to check role-specific visibility. This exercise checks what each account sees. Direct access denial is covered separately by the test suite.
- **Connectivity.** The public API returns `200` for `GET /health` and `401` for an anonymous `GET /me`. These responses verify the connection and the profile route's sign-in requirement.

### Role-based extension labs

- [5.5.4 Rate a saved answer]({{< relref "/5-Workshop/5.5-Exercises/Feedback" >}}) using a saved synthetic record.
- [5.5.5 Send a support request]({{< relref "/5-Workshop/5.5-Exercises/Support" >}}) with a draft and an explicit sharing check.
- [5.5.6 Draft, review and publish a policy]({{< relref "/5-Workshop/5.5-Exercises/Publication" >}}) while checking what the customer can see at each stage.

## 6. Monitoring and troubleshooting

| Signal | Check |
|---|---|
| Login loops or returns to the guest view | Confirm the public app URL and look for the Cognito callback origin. Open a fresh tab if CloudFront or the browser still serves an earlier entry page. |
| PDF remains processing | Inspect the document status, dispatcher and worker logs, the SQS age and dead-letter metrics, and recovery events. Check for a supported input and any OCR configuration before repeating an upload. |
| Answer has no citation | Verify the source scope and document readiness, then ask for one clause. A citation whose exact passage cannot be matched is shown without a fabricated highlight. |
| Access is denied | Check the role and account ownership. Use request IDs and timestamps for investigation without sharing account IDs, tokens, presigned URLs or document contents in workshop evidence. |

### From a learner’s symptom to an operator’s check

- **Learners** record the time of the error, sample filename, exercise step, visible status, and message. If the file and question controls look correct, also record the selected scope.
- **Operators** use the symptom to choose where to look. A missing document calls for checking upload and submission. A document that remains processing calls for checking the dispatcher, queue, and worker. A ready document with the wrong citation page calls for checking passage-to-page mapping.
- **When handing off an issue**, use sample data and describe how to reproduce it. If an exercise needs an additional account or approval for a model call, record the reason so an authorized person can continue.

A useful issue record includes the time, one-page sample PDF, extraction mode, expected page 1, and the actual behavior. This is enough for another reader to repeat the same steps.

## 7. Cost estimation and optimization

The [official AWS Pricing Calculator](https://calculator.aws/#/estimate?id=3db741ab8ea57119cfcc0625e23fc9a0b67e57bb) estimates **USD 4.40/month** for 11 services, including Claude Haiku 5.5 Global in Singapore. Assumptions include 20,000 API requests and 200 OCR pages per month. The calculator uses a scheduled-delivery proxy and rounds DynamoDB PITR to 1 GB. Actual charges can differ. The Proposal figures of **USD 7.10 and 11.97/month** use the two scenarios in a separate workload model. [Compare the assumptions in the cost chapter]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}}).

The project uses **USD 50/month** as its planning ceiling. Before a paid exercise, the project owner checks account-wide spending and forecast. AWS Budgets alerts can lag behind usage. Compare actual OCR pages, model tokens and log volume against the estimate. [AWS Budgets update behavior](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html).

## 8. Cleanup

After the lab, the authorized operator checks that test data was removed within the approved scope. Test account and AWS resource cleanup follow a separate procedure that verifies terminal deletion and object versions where applicable.

When cleanup is approved, open **Tài liệu của tôi**, confirm the sample PDF's filename and choose **Xóa** (Delete) on its row. In **Lịch sử hỏi đáp**, you can remove the practice answer using **Xóa cuộc hỏi đáp** (Delete conversation). For an isolated environment, inventory the exact stack, retained or versioned S3 objects, DynamoDB tables, log groups, queues, alarms, artifacts and DNS before preparing a cleanup plan. Apply data retention and backup rules and recheck billing after any separately approved cleanup. Preserve the public evaluation URL and its storage during review.

After the sample disappears from your library, sign out and confirm that navigating back does not display your private workspace. The library is a user-facing check. Separate cleanup evidence verifies terminal deletion, S3 versions and disposable account removal.

## 9. Verification evidence

| Date (ICT) | Check | Recorded result |
|---|---|---|
| 27 November 2026 | The project owner submitted one AI question on AWS against an authorized real policy PDF | The API returned HTTP 200 and one correct citation to page 2 of an 11-page PDF. |
| 28 November 2026 | The signed-in user reopened the saved answer | The matching sentence was highlighted. Both the full excerpt and full page could be expanded without another AI request. |
| 28–29 November 2026 | Local application checks | The report recorded 490 Python tests passed, 11 live cases skipped and 123 frontend tests passed. SAM built all six functions. |
| R6 historical | Live document and answer acceptance | Profile A passed. Profile B verified 11/13. E2 failed grounding and X2 failed final attribution; the precise X2 model error was not established. I1/I2 passed and all eight completed campaign cleanups were verified. |
| R6 historical | OCR | The 300-DPI English fixture passed text extraction on both pages. O1 failed the answer gate, O2 was unexecuted and Vietnamese OCR missed in exploratory testing. |
| R7-RC2 · 8 December 2026 ICT | Deployment and public smoke | API and Worker updated, 68/68 physical resource identities preserved. CloudFront publication and invalidation completed. Public GETs passed 12/12 and health returned HTTP 200 with `status=healthy`. |
| R7-RC2 · offline | Regression and mock acceptance | Backend 637 PASS / 11 live SKIP; frontend 138 PASS; Golden RAG 13/13; integrated QA 250 PASS; final focused QA 28 PASS. The integrated mock counted 119 submissions, six synthetic answers and terminal cleanup for four documents and two accounts. Suites may overlap. |
| R7-RC2 · production acceptance | Partial | E2, X2, O1, O2, F1 and C1 were not accepted live on RC2. The API-only runner was blocked by scope and recovery limits. Authenticated browser and ordinary UI upload remain unverified. Runtime delivery through both DLQs, scheduled recovery execution and SNS email delivery remain unverified. |
| Separate SS1 environment · 10–11 December 2026 | SS1 architecture acceptance | **63 PASS / 0 PARTIAL / 0 FAIL** at commit `8d52458`. The record verifies public signup, authenticated browser flow, citations, OCR, both DLQs, Recovery and SNS email in this environment. [Acceptance matrix](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv) |

The downloadable PDF for Labs 1–2 contains a **30-day clause on page 1**. The 27–28 November check used a different PDF and cited page 2. In SS1, the original F1 was correctly refused because its document did not state a filing deadline. A separate control case verified an explicit 30-day clause. The table attributes browser results to the environment where they were observed.

For your own run, record the time, answer mode, PDF status, citation page, matching clause and pass or fail result. Use the sample PDF and hide account details if you capture the screen.

### Exercise record for handoff

| Field | What to record |
| --- | --- |
| Environment and time | Approved application URL and time of the run. |
| Input and mode | Sample filename, page count, selected scope, and answer mode. |
| Expected outcome | A specific answer, citation page, or missing-evidence message. |
| Observation | The result you saw and the first step where it differed. |
| Conclusion | Pass, fail, or not run, with the reason when applicable. |

For the presentation, use the sample PDF and recorded evidence to explain the clause, its source page and the insufficient-evidence response. [See the walkthrough order]({{< relref "/5-Workshop/5.7-PolicyAssistant/Demo" >}}).

[Download the redacted evidence](/aws-internship-worklog/evidence/fcaj-final-citation.json) · [Application handover]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}}) · [FCAJ workshop reference](https://workshop-sample.awsfcaj.com/5-workshop/)

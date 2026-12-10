---
title: "Final workshop — PDF to cited answer"
date: 2026-11-29
weight: 1
menuTitle: "Hands-on workshop"
pre: " <b> 5.1.1. </b> "
---

{{< project-navigation >}}

## FCAJ / DNTU final submission · December 2026

R7-RC2 is deployed with **60/63 strict SS1 conformance** and **57 routes, 56 JWT**. The frozen **63/63 offline candidate** specifies **56 routes, 55 JWT**. One health route is public in both. Runtime acceptance is partial: 26 verified at their recorded scope, 24 partial and 13 unverified. Migration remains frozen pending evidence for the affected legacy writes.

Use historical R6 synthetic evidence for the workshop demonstration: F1 = 30 days (page 1); C1 = 7 business days (page 2). The linked sample PDF remains a separate practice asset.


**Final handover · 8 December 2026 ICT.** R7-RC2 was deployed with partial production acceptance. For a review without additional cloud requests, show the public guest view from the recorded smoke evidence and replay the historical R6 synthetic examples F1 (30 days, page 1) and C1 (seven business days, page 2). Use the hands-on steps only with a separately authorized environment and synthetic documents. The one-page download below is practice material, separate from the three-page acceptance fixture.

## 1. Overview

**Allow about 20 minutes.** You will act as a customer of an accessories shop, upload a warranty policy and answer a question by finding the relevant clause in the PDF. By the end, you can show the clause and page, confirm which document was searched, and explain what the app does when it cannot find support for an answer.

[Open the public Policy Assistant](https://djreo5eptvwk5.cloudfront.net/#assistant) · [View the application source](https://github.com/HuynhHao080/aws-policy-assistant)

![Policy Assistant before sign-in](/aws-internship-worklog/images/policy-assistant/fcaj-final-public-start.png)

This is the guest screen of the hosted CloudFront app. **Đăng nhập / Đăng ký** opens Cognito sign-in. Cognito returns you to the app after authentication.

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
- [Download the one-page sample warranty policy](/aws-internship-worklog/workshop/policyos-warranty-sample.pdf). This is a fictional policy written in English. You can also use a text-based PDF you are allowed to share. The app lists a 10 MiB limit, with up to 100 text pages or 10 scanned pages.
- Select **Trích nguồn không dùng AI** before submitting a question to skip the model call. Uploading and processing PDFs still use AWS resources. For a presentation, you can open an authorized saved answer or use the evidence in section 9.

## 3. Architecture and data flow

| Step | What to follow |
|---|---|
| Open and sign in | CloudFront reads the private frontend S3 origin through Origin Access Control (OAC). Cognito handles login. API Gateway validates JWTs, and Lambda checks the account's role and ownership. |
| Upload from the web app | `POST /documents/upload-session` returns a presigned form. The browser uploads directly to the private versioned S3 document bucket, then calls the existing `POST /documents/submit` route to queue processing. |
| Optional strict API upload | A client requests `require_version=true`, reads the uploaded S3 `VersionId`, then calls `POST /documents/submit-versioned` with the expected version and SHA-256. The API checks that exact object before recording metadata for processing. The current web app uses the route in the row above. |
| Process | DynamoDB Streams sends metadata changes to the dispatcher, which queues work in SQS. The worker calls an isolated PDF parser and can use Textract for eligible scans. The worker stores the PDF and extracted text in S3. EventBridge invokes a recovery Lambda every minute to check for stalled work. |
| Ask and cite | The app ranks passages in the selected scope. In AI mode, Lambda sends selected passages to Bedrock and validates the citations before saving the answer. Open a citation to read the PDF page your account is authorized to see. |
| Observe | CloudWatch collects logs and metrics, and SNS carries alerts. The dispatcher and worker flows have separate dead-letter queues so operators can tell dispatch failures from processing failures. |

The 8 December 2026 ICT deployment record shows stack `policy-assistant` in `ap-southeast-1` with the RC2 API and Worker, four QUEST 15 functions, 68 unchanged physical resource identities, 57 routes and 57 integrations. Cognito JWT protects 56 routes, including the strict submit route. `GET /health` is public. Scheduled recovery runs on a one-minute rule. R3 staging is a separate stack.

{{% notice warning %}}
**Bedrock can process requests outside Singapore.** The app calls `global.anthropic.claude-haiku-5-5` from Singapore. CloudTrail Event History recorded `inferenceRegion = eu-west-1` for one application `Converse` call at **18:30:32 ICT on 27 November 2026**. The global profile can select a commercial AWS Region that supports the model for each request. [AWS cross-Region inference documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html).
{{% /notice %}}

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

3. For an authorized release only, review the version-pinned template and CloudFormation change set against the deployed stack. Preserve the user pool, data stores and public distribution. The reviewed public release uses one scoped API Gateway invocation permission for the main Lambda. Do not rerun the staging recovery or deploy an old template over either stack.
4. After approval and backend verification, publish the built frontend assets to the intended existing origin. Verify the fingerprints and public runtime configuration, then update the entry page and invalidate its CloudFront cache. Retain existing hashed assets for rollback.
5. Use Hugo 0.167.0 in the separate worklog checkout. Run `hugo server` to preview the documentation locally.

For the full source procedure and guardrails, use the [reproduction guide](https://github.com/HuynhHao080/aws-policy-assistant/tree/main/docs/reproducibility) alongside the reviewed local submission deployment guide.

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

The [official AWS Pricing Calculator](https://calculator.aws/#/estimate?id=3db741ab8ea57119cfcc0625e23fc9a0b67e57bb) estimates **USD 4.40/month** for 11 services, including Claude Haiku 5.5 Global in Singapore. Assumptions include 20,000 API requests and 200 OCR pages per month. The calculator uses a scheduled-delivery proxy and rounds DynamoDB PITR to 1 GB. Actual charges can differ. The [previous cost chapter]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}}) preserves the earlier cross-check.

The project uses **USD 50/month** as its planning ceiling. Before a paid exercise, the project owner checks account-wide spending and forecast. AWS Budgets alerts can lag behind usage. Compare actual OCR pages, model tokens and log volume against the estimate. [AWS Budgets update behavior](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html).

## 8. Cleanup

The unexecuted API acceptance plan reserved an estimated USD 2. It incurred no campaign charge. Keep all AWS detection, inference and destructive cleanup separate from the presentation. If a future exercise is approved, verify terminal document and account deletion and absence of versions or delete markers for the tested prefixes. Review actual billing separately.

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

**Handover ready. Production acceptance is partial.** Live runs established AWS document processing, access isolation and page-level OCR extraction under the tested conditions. Answer correctness and supporting citations have separate acceptance checks. Earlier browser evidence covers opening a saved citation.

For your own run, record the time, answer mode, PDF status, citation page, matching clause and pass or fail result. Use the sample PDF and hide account details if you capture the screen.

### Exercise record for handoff

| Field | What to record |
| --- | --- |
| Environment and time | Approved application URL and time of the run. |
| Input and mode | Sample filename, page count, selected scope, and answer mode. |
| Expected outcome | A specific answer, citation page, or missing-evidence message. |
| Observation | The result you saw and the first step where it differed. |
| Conclusion | Pass, fail, or not run, with the reason when applicable. |

For the handover demonstration, use the recorded text-PDF cases on `policy-standard.pdf`. **F1** shows the 30-day refund-request window on page 1. **C1** shows the seven-business-day processing clause on page 2. Open or show each supporting passage. Present the saved-citation browser proof as a separate recording. The one-page English PDF in Labs 1 and 2 is a practice sample.

[Download the redacted evidence](/aws-internship-worklog/evidence/fcaj-final-citation.json) · [Application handover]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}}) · [FCAJ workshop reference](https://workshop-sample.awsfcaj.com/5-workshop/)

### QUEST 26 deadline recovery

The frozen 19d15c0 candidate was deployed to a separate acceptance stack. After the first four rollbacks, CloudFormation preserved successful resources and completed an in-place retry of the failed API stage. Readback verified 56 routes, 55 JWT protections, six Lambdas, seven tables, two DLQs and nine alarms. Public delivery and health, tenant isolation and two pages of English OCR passed. E1 and E2 correctly abstained. F1, C1, O1 and O2 returned refusals in the candidate run, so end-to-end AI acceptance remains partial. Production R7-RC2 stays at 60/63 strict. The demonstration uses historical F1 and C1 evidence from R6.

Separate Chromium checks verified PKCE S256, ordinary upload, logout, and desktop/mobile layout. Runtime evidence covers the stream-to-Worker, Parser and S3 flow, stale-lease recovery, and S3 PUT reconciliation after a lost receipt. The native Dispatch DLQ passed. The native Document DLQ received the message after three Worker timeouts. The alarm action reached SNS. Email delivery remains unverified.

### Runtime closure update · 11 December 2026

Commit `3c4de49` runs on the separate acceptance stack after two API-code-only updates. All 68 resource identities remain stable, with 56 routes and 55 JWT protections. Authenticated application checks confirmed C1 on page 2 and O2 on page 1. E1/E2 abstained correctly. The original F1 source describes invoice eligibility. An independently authored clause with a filing deadline supported the 30-day answer on page 1. O1 still abstained after the OCR update. Browser citation-navigation acceptance and mailbox confirmation for signup OTP and SNS are open. Feedback, staff replies and policy publication were exercised with synthetic users. Existing R7-RC2 production remains unchanged.

### Final acceptance evidence · 11 December 2026

Commit `8d52458` runs on the acceptance stack with 68 unchanged resource identities, 56 routes and 55 JWT protections. The 63-row matrix records 63 PASS, 0 PARTIAL, 0 FAIL. Cognito public signup, email OTP and the Signup Guard counters were verified. The browser opened the cited page from the original answer, and the pinned versions, file checksum and tenant rejection matched. The original F1 fixture describes an invoice condition, while the separate filing-deadline fixture supports the 30-day answer. O1 passed after secure normalization of redundant model quotations. The recipient confirmed the SNS email matching the controlled CloudWatch alarm. QUEST 26 closed with 63/63 verified on the isolated stack. The production stack remains unchanged.

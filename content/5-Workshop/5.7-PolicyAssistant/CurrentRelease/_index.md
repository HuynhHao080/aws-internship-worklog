---
title: "Primary release — features, verification and handover"
date: 2026-11-04
weight: 2
menuTitle: "Release and handover"
pre: " <b> 5.1.2. </b> "
---

{{< project-navigation >}}

## December 2026 submission status

**R7-RC2 deployed, partial production acceptance.** Strict SS1 score: **60/63**. The **63/63 offline candidate** and its final **56-route / 55-JWT** contract remain frozen. The transitional Change Set was prepared and left unexecuted. Missing legacy PUT outcome or durable ownership-bound reconciliation evidence blocks migration. Historical authenticated, browser, OCR and answer results remain bounded to the specific releases and fixtures tested.


## Final R7-RC2 handover · 8 December 2026 ICT

**Deployed with partial production acceptance.** API and Worker RC2 were deployed to the public stack. Public smoke passed 12/12 and health was healthy. The [final workshop]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) records the deployment, offline verification and demonstration using historical F1/C1. R6 Profile B remains 11/13. The final RC2 six-case API campaign, authenticated browser and ordinary UI upload have no live acceptance. The current SS1 originals and supplementary as-built report are in the local submission package.

The sections below retain their original release dates and describe earlier evidence.


**PDF text reader.** Open extracted text from the library or jump directly from a citation. Find terms without accents, highlight matches, jump to a page and download TXT. Nine live API checks passed with a synthetic two-page PDF, and the test account was removed. [Verification](https://github.com/HuynhHao080/aws-policy-assistant/blob/main/docs/pdf-text-verification.md).

**Primary application model:** Global Claude Haiku 5.5. The application ranks extracted PDF and policy text by keywords. Dated verification reports record their respective releases. [Model cutover evidence](https://github.com/HuynhHao080/aws-policy-assistant/blob/main/docs/haiku55-migration.md).
# Policy Assistant — primary release, 4 November 2026

## Handover update · 12 November 2026

- **Policy rollback.** Open the policy in Administration → Policies. Expand **Previous publication** and restore it as a draft for review. The current publication stays available until a separate publish action. The app keeps one prior, distinct publication per policy from the time of this release.
- **Customer support.** Customers can filter loaded requests by staff reply and open status. Staff can filter loaded requests by waiting time, oldest first. A public staff reply clears the waiting indicator on active requests. The queue excludes resolved and closed requests.
- **Assistant.** Customers can ask a follow-up from their own history, compare excerpts, download an answer as TXT and prepare a support draft for review.

The application release passed 341 local Python tests and 86 frontend tests. Eleven live tests were skipped in this run. The handover still requires approved shop content and owner-run checks for the real model, recovery email and operational alerts. [Source and handover checklist](https://github.com/HuynhHao080/aws-policy-assistant/blob/0c96b04204261ae160dd1da8b1d8818a266897fb/docs/FEATURE-STATUS.md) · [Application CI](https://github.com/HuynhHao080/aws-policy-assistant/actions/runs/43078191728).

**[Submission pack]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}})**

**Proposal updated 6 November:** [Problem, scope, architecture, COST, plan and risks]({{< relref "/2-Proposal/CurrentSolution" >}}). COST contains assumed inputs; the total awaits Calculator and the student must design the architecture diagram.

**Earlier release — support collaboration:** [Assignment, handover and internal notes]({{< relref "/5-Workshop/5.7-PolicyAssistant/SupportTeam" >}}) is deployed: **322 Python / 67 frontend / 20 HTTP checks passed**, three QA accounts and the test ticket cleaned; 40 frontend files and six Lambda hashes matched. No model, PDF/OCR or email calls. Sections below preserve evidence from earlier releases.

**New5November extension:** [Time-bounded policies and AI source checks]({{< relref "/5-Workshop/5.7-PolicyAssistant/PolicyValidity" >}}) is deployed:298Python/59frontend passes,16API checks and successful cleanup. The reproducible demo covers UTC+07dates, draft isolation, pagination and changes before final source checking. No new AWS service or live model call was required. The31file/251test figures below remain earlier snapshots.

> Publication follow-up,5November2026, after explicit owner approval: application commit`82f37d2` was pushed and [CI passed](https://github.com/HuynhHao080/aws-policy-assistant/actions/runs/42050386735); worklog commit`a48cd06` [deployed to GitHub Pages successfully](https://github.com/HuynhHao080/aws-internship-worklog/actions/runs/42049972955). The primary AWS frontend was republished and invalidated;31frontend files and6Lambda hashes match the release artifact. CloudFormation reported no backend updates to perform. No service, budget/quota or model increase occurred. This is not new model, visual-browser, load or restore acceptance. Earlier local/unpublished statements describe the pre-publication snapshot. [Publication report](https://github.com/HuynhHao080/aws-policy-assistant/blob/main/docs/PUBLICATION-2026-11-05.md).

Application: [Policy Assistant](https://djreo5eptvwk5.cloudfront.net/). Application repository: `HuynhHao080/aws-policy-assistant`, canonical folder `[local checkout]`. Separate worklog: `HuynhHao080/aws-internship-worklog`. Unpushed local source is not automatically available in the public repository. This guide is AI-assisted review material, not a record of the student's personal execution or FCAJ approval.

On5November the student requested local synchronization into `[local checkout]`. This is a second checkout of the same application GitHub repository, not the worklog or a new AWS target. Local synchronization does not commit/push or publish a website; historical evidence and environment-specific configuration are retained/backed up as recorded in the synchronization report.

## Problem and product boundaries

Help a small shop answer policy questions using published sources and customer-private documents, with explicit consent before handing a question to staff. Current shop policies are fictional DEMO content. There is no order/payment integration, automatic refund, diagnosis of product damage or binding business commitment. No real operator has approved business policies.

## Implemented functionality and personal verification

| Flow | Behavior and boundary to explain |
|---|---|
| Identity | Cognito signup, verification, PKCE login and recovery; administrator authorization enforced on the backend |
| Private PDFs | 10 MiB/file, 100 text pages or 10 scanned pages; pinned S3 version, explicit failure state, owned library/rename/download/delete |
| Background work | Metadata stream → dispatcher → SQS → worker; isolated parser, Textract for scans, recovery/retries/DLQs |
| Questions | Lexical ranking over approved policies and PDFs. Global Claude Haiku 5.5 returns cited answers. |
| History | Owner-only, 30-day expiry, export/delete; expired records hidden before asynchronous TTL removal |
| Policies | Separate drafts/publication, archive/restore/discard, revisions and audit; administrators cannot read private customer PDFs by virtue of their role |
| Support | Explicit customer consent, unverified category/order reference, in-app replies; staff filters/status/priority; no automatic email or PDF/history attachments |
| Shop | Draft/publish/withdraw/discard contacts; live mode requires details and confirmation; configuration is not automatically an AI source |
| Quality | Helpful/not-helpful, controlled reasons, change/withdrawal; revisions/idempotency; aggregate-only administrator dashboard for current/previous UTC answer cohorts and JSON export |
| Account deletion | Block access first, asynchronously purge private data and all object versions; identifier-free cohort totals may outlive private history |

Source references: `policy_assistant/app.py`, `assistant.py`, `pipeline.py`, `quality.py`, `tickets.py`, `shop.py`, `policy_admin.py`, `pdf_parser.py`, `template.yaml`, `frontend/src/`. Read `docs/api-contract.md` and `docs/production-runbook.md`. Verify actual route names before writing examples; do not invent endpoint names.

## Data flows for the student's own architecture

A private frontend S3 origin is served through CloudFront HTTPS. Cognito supplies identity; API Gateway validates JWTs; Lambda authorizes each resource. Owned PDFs enter private versioned S3, and persisted DynamoDB metadata drives asynchronous dispatch. The parser has no general service permissions. Bounded retrieval precedes generation; answer/history and quality persistence use transactions with deletion guards.

Storage and OCR are in Singapore. Global Claude Haiku 5.5 may process questions and excerpts in other AWS Regions.

**Historical November note.** The authoritative SS1 diagram is now in the final submission. The original design checklist follows. Personally design/draw it with [official AWS icons](https://aws.amazon.com/architecture/icons/). Mark trust boundaries, private/shared data, synchronous/asynchronous calls, retries/DLQs and cross-region excerpts. Explain payload, authorization and failure handling for each arrow. An AI worksheet is not a student-designed final architecture.

## Recorded verification — not rerun by building this worklog

[Download sanitized evidence](/aws-internship-worklog/evidence/policy-assistant-2026-11-04.json). Only allowlisted fields and source-report hashes are exported; no JWTs, customer IDs or question/answer text. The JSON includes original check times.

| Type | 4 November release report | Scope |
|---|---|---|
| Python 3.12 | 251 passed, 11 skipped | Local/mocked suite; opt-in live tests disabled |
| Frontend | 54 passed and build | Node/synthetic DOM, not browser visual acceptance |
| Real quality APIs | 15 checks passed | Two disposable identities and year-2000 fixture excluded from normal dashboard; operator persistence helper plus actual feedback APIs; no model/PDF/email calls |
| Fixture cleanup | Passed in report | Disposable identities, history partitions and cohort removed; no current-month seeding |
| Artifacts | 6 Lambdas, 31 frontend files | Release hash/metadata comparisons; not screenshots, benchmarks or fresh login acceptance |

Code SHA-256: `974197f606822d42a51a922694a30de95be06ac57a5a4ff30c1837089ab94273`. No new load, backup-restore, alert delivery, model accuracy or visual-browser result is asserted. Historical October B4/B5/B5-R7 and CI evidence belongs to the earlier environment and is retained unchanged.

## Local reproduction and worklog synchronization

Use Python 3.12, Node 26 and AWS SAM CLI. Follow the application README: install `policy_assistant/requirements.txt` and `tests/requirements.txt`; run `npm ci --prefix frontend --ignore-scripts`, `npm run build --prefix frontend`, `npm test --prefix frontend`, `python -m pytest tests -q`, `sam validate --lint --region ap-southeast-1`, and `sam build`. Local unit/build results do not establish deployed AWS configuration. Do not enable live-test variables or invoke smoke/model scripts for local checks. Example frontend configuration has no real backend and disables login.

```powershell
# Application repo: read-only drift check, no AWS/Git/site writes
python scripts/sync_fcaj_worklog.py --worklog [local checkout]
# Apply managed technical notes, backing up every changed destination
python scripts/sync_fcaj_worklog.py --worklog [local checkout]
# Worklog repo, exact extended Hugo version used in CI
hugo --minify
```

The tool only updates managed blocks in an explicit page allowlist, the two release guides and sanitized JSON. It does not edit daily records/photos/profile or publish blogs, push Git or deploy. Backups/manifests are stored in the application's `.deployment/worklog-sync-*`. Use Hugo extended **0.167.0**, matching CI, and verify official download checksums before execution.

## Seven-minute demo — not yet personally recorded/executed

| Minute | Personal action and explanation |
|---|---|
| 0–1 | Explain the shop problem, DEMO label and your own architecture |
| 1–2 | Account A uploads a synthetic PDF and follows processing; claim OCR only if a scanned PDF was actually used |
| 2–3 | Ask one supported and one unspecified-policy question; inspect source/page and explain retrieval scope |
| 3–4 | Account B cannot read A's PDFs/history; keep tokens and signed URLs out of recordings |
| 4–5 | Submit consented support and staff reply; show private content is not silently attached |
| 5–6 | Rate/change/withdraw feedback; view aggregates and explain why they are not accuracy |
| 6–7 | Draft/publication, audit, costs and limits; use only measurements with matching provenance/date |

This is a plan, not passing evidence. Seeded API latency is not real model output or a performance measurement. Do not run poison/load/fault tests or delete infrastructure during the demo. Cloud cleanup requires a separate defined scope and inventory of data, versions and retained resources. No cloud cleanup occurs in this synchronization.

## Current COST preparation — Calculator artifact still missing

The target budget is USD 30–50 per month. The older test estimate is historical.

Assume 50 MAU, 100 PDFs/month, 200 OCR pages, and 1,000 answers × 8,000 input and up to 900 output tokens.

Enter each service in [AWS Pricing Calculator](https://calculator.aws/) with the actual regions: Global Haiku 5.5 from Singapore; Singapore Textract/API/Lambda/DynamoDB/S3; CloudFront according to audience geography. Include parser/recovery/dispatcher/signup Lambdas, failed/duplicate work, transactions/indexes/PITR, all object versions, transfer, Cognito, CloudWatch logs/alarms/dashboard and SNS. Do not assume free-tier eligibility or subtract credits. Use [official Bedrock pricing](https://aws.amazon.com/bedrock/pricing/) and each service's dated pricing page. No new verified unit rates or total USD are claimed for this scenario. If Calculator lacks a model/dimension, attach an explicit calculation from official pricing instead of omitting it. Save the real share URL/export, date and assumptions before marking COST complete.

## Personal requirements still pending

### Additional source handover verification — 5 November 2026

An integrity-checked source ZIP was extracted into a new folder. A separate Python3.12 virtual environment installed the extracted requirements; frontend dependencies used `npm ci` and the extracted lockfile. **273Python tests passed,11live tests skipped;54frontend tests passed; SAM build for all six functions and validate/lint passed.** The initial SAM build failed because PATH selected Python3.13; selecting the actual Python3.12 directory fixed it without relaxing the runtime requirement.

This new local result includes22additional synchronization/export safeguards; it does not replace the historical cloud-release251/54/15counts above. System toolchains and package download caches were shared; this was not a new machine/container/AWS account. No model or live AWS acceptance was run. `scripts/source_bundle.py` excludes real connection settings, credentials, builds/dependencies and Git history; pattern checks are not a full secret audit. Application references: `docs/reproducibility/README.md`, `VERIFICATION-2026-11-05.md`, and `requirements-verified-2026-11-05.txt`. CI now includes a local archive integrity step, but no new GitHub CI run or public publication is claimed.

Articles 3.4–3.6 are drafts: review technical details, add actual personal contributions, publish and record real URLs/dates. Office/event evidence, internship dates, a self-designed diagram, Calculator and demo recording require genuine evidence. Do not generate attendance dates, photographs or self-assessment scores. Read the [workshop rules](https://hcm-rules.awsfcaj.com/3-project/) and [scoring criteria](https://hcm-rules.awsfcaj.com/5-scoring/) before submitting; test counts do not establish a grade or eligibility.

### QUEST 26 deadline recovery

The frozen 19d15c0 candidate was deployed to a separate acceptance stack. After the first four rollbacks, CloudFormation preserved successful resources and completed an in-place retry of the failed API stage. Readback verified 56 routes, 55 JWT protections, six Lambdas, seven tables, two DLQs and nine alarms. Public delivery and health, tenant isolation and two pages of English OCR passed. E1 and E2 correctly abstained. F1, C1, O1 and O2 returned refusals in the candidate run, so end-to-end AI acceptance remains partial. Production R7-RC2 stays at 60/63 strict. The demonstration uses historical F1 and C1 evidence from R6.

Separate Chromium checks verified PKCE S256, ordinary upload, logout, and desktop/mobile layout. Runtime evidence covers the stream-to-Worker, Parser and S3 flow, stale-lease recovery, and S3 PUT reconciliation after a lost receipt. The native Dispatch DLQ passed. The native Document DLQ received the message after three Worker timeouts. The alarm action reached SNS. Email delivery remains unverified.

### Runtime closure update · 11 December 2026

Commit `3c4de49` runs on the separate acceptance stack after two API-code-only updates. All 68 resource identities remain stable, with 56 routes and 55 JWT protections. Authenticated application checks confirmed C1 on page 2 and O2 on page 1. E1/E2 abstained correctly. The original F1 source describes invoice eligibility. An independently authored clause with a filing deadline supported the 30-day answer on page 1. O1 still abstained after the OCR update. Browser citation-navigation acceptance and mailbox confirmation for signup OTP and SNS are open. Feedback, staff replies and policy publication were exercised with synthetic users. Existing R7-RC2 production remains unchanged.

### Final acceptance evidence · 11 December 2026

Commit `8d52458` runs on the acceptance stack with 68 unchanged resource identities, 56 routes and 55 JWT protections. The 63-row matrix records 63 PASS, 0 PARTIAL, 0 FAIL. Cognito public signup, email OTP and the Signup Guard counters were verified. The browser opened the cited page from the original answer, and the pinned versions, file checksum and tenant rejection matched. The original F1 fixture describes an invoice condition, while the separate filing-deadline fixture supports the 30-day answer. O1 passed after secure normalization of redundant model quotations. The recipient confirmed the SNS email matching the controlled CloudWatch alarm. QUEST 26 closed with 63/63 verified on the isolated stack. The production stack remains unchanged.

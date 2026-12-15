---
title: "Architecture and data flow"
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

[![PolicyOS AI SS1 architecture diagram](/aws-internship-worklog/images/2-Proposal/policyos-ai-ss1-architecture.png)](/aws-internship-worklog/images/2-Proposal/policyos-ai-ss1-architecture.png)

## Follow one PDF

1. **Sign in.** CloudFront serves the site from a private S3 bucket through OAC. Cognito authenticates the user. API Gateway validates the JWT and Lambda checks role and ownership.
2. **Upload.** The API issues a presigned upload session. The browser sends the PDF directly to S3. Submission records the object version and metadata needed for processing.
3. **Process in the background.** DynamoDB Streams sends the metadata change to Dispatcher, which queues work for the Worker in SQS. The Worker reads the recorded version and extracts text. It uses Textract when an eligible scanned PDF and the environment configuration call for it.
4. **Ask and open the source.** The API searches sources within the authorized scope. AI mode sends selected passages to Bedrock. Opening a private citation checks document access again.

A successful upload means S3 received the file. **Ready** means the Worker completed processing and the interface can read the text.

## Follow the submitted PDF version

1. In the browser flow, `POST /documents/upload-session` creates a session and returns a signed upload form. After S3 receives the file, the browser sends the document ID and object key to `POST /documents/submit`. Successful submission makes the job eligible for background processing.
2. On SS1, the API checks the owner, session key and file integrity. The submitted record includes the S3 version and SHA-256. The Worker uses that recorded version, so another upload with the same display name cannot change the source of a submitted job.
3. Version-bound QA goes further by requesting a strict session and supplying `expected_version_id` and `expected_sha256`. SS1 uses `/documents/submit` for both modes. R7-RC2 still has the compatibility route `/documents/submit-versioned`. The browser lab uses the flow in step 1.

## Service choices in the Well-Architected Framework

| Pillar | Design decision and evidence |
| --- | --- |
| Operational excellence | CloudWatch provides metrics and logs. SNS delivers alerts. Section 5.6 shows how to trace a job across services. |
| Security | Cognito authenticates users, API Gateway validates JWTs, and the API checks ownership. The document bucket is private. The captures below and the cross-account test in the matrix cover different parts of the control. |
| Reliability | SQS buffers jobs. Dead-letter queues retain failed work. Recovery checks overdue jobs. The SS1 record includes a worker timeout and native redrive. |
| Performance efficiency | The browser uploads directly to S3 and Lambda processes the document in the background after submission. This reduces payload traffic through the API and allows users to track progress. |
| Cost optimization | Use the text layer before falling back to Textract, use Bedrock in AI mode, and apply request limits. Section 5.7 covers the cost assumptions and cleanup. |

## Console captures for reference

![API Gateway applies JWT authorization to POST documents submit](/aws-internship-worklog/images/policy-assistant/ss1-console/a2-api-jwt.jpg)

This capture from **SS1 acceptance in Singapore** shows JWT on the submit route. The [acceptance matrix](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv) records document ownership checks separately. SS1 had **56 routes, 55 JWT-protected**. Public R7-RC2 had **57 routes, 56 JWT-protected** in its separate deployment record.

## Check the boundaries in the flow

| Boundary | What to read |
| --- | --- |
| Identity → API | Cognito authenticates the account, API Gateway checks JWT, and the API checks application permissions. Two test accounts provide a document-ownership control. |
| Upload session → S3 | The document bucket has versioning. The submitted record points to a version so the Worker can read the right upload even when display names match. |
| Metadata → queue | The metadata stream records old and new images. Dispatcher receives the change and sends the work to the Document Queue. |
| Question → source page | Verify **the file, page and clause**. When the document lacks evidence, the answer should identify the missing information. |

### Additional configuration captures

- [Cognito · Extensions](/aws-internship-worklog/images/policy-assistant/ss1-console/a7-cognito-trigger.jpg) shows Signup Guard attached to the Pre sign-up trigger.
- [S3 · Properties](/aws-internship-worklog/images/policy-assistant/ss1-console/a5-s3-versioning.jpg) shows Bucket Versioning **Enabled**.
- [DynamoDB · Exports and streams](/aws-internship-worklog/images/policy-assistant/ss1-console/a6-dynamodb-stream.jpg) shows the stream **On** with **New and old images**.

These captures record SS1 configuration. The acceptance matrix records separate checks for signup, processing the correct version and dispatching work.

[Next · Build and deployment]({{< relref "/5-Workshop/5.4-Deployment" >}})

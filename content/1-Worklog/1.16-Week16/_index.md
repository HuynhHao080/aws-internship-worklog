---
title: "Week 16 Worklog"
menuTitle: "Week 16 Worklog"
date: 2026-10-18
weight: 16
chapter: false
pre: " <b> 1.16. </b> "
---

### Week 16 Objectives:

- Map the PDF upload from the browser to private document storage.
- Define how to track background processing and open the cited source page.

### Tasks for the Week:

The dates organize the design topics across the week.

| Day | **Activity** | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Signed PDF upload session** <br> - Map how the browser requests an upload session, receives a presigned form, and sends the PDF directly to a private S3 bucket. <br> - Identify what links the upload session to the document and its owner. | 12/10/2026 |  | [PDF workflow workshop]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| Tue | **File submission and status** <br> - Distinguish uploading the file to S3 from submitting it for processing through the API. <br> - List the DynamoDB metadata needed for tracking, including document ID, owner, S3 version, and processing status. | 13/10/2026 |  | [PDF workflow workshop]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| Wed | **Background processing with SQS** <br> - Draw the flow from document metadata to SQS and from the queue to a worker. <br> - Identify what to show while a document is processing, ready, or failed. Note how failed messages can be retained for investigation. | 14/10/2026 |  | [PDF workflow workshop]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| Thu | **Linking excerpts to PDF pages** <br> - Define the information a citation needs: document ID, page number, and the supporting excerpt. <br> - Outline how opening a citation leads to the source page after an account access check. | 15/10/2026 |  | [PDF workflow workshop]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| Fri | **PDF workflow checks** <br> - Define a test case for a PDF with a clearly stated clause, from upload through opening the cited page. <br> - Add an out-of-scope question to check how the app reports insufficient evidence. | 16/10/2026 |  | [PDF workflow workshop]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |

### Week 16 Implementation Notes:

#### Monday (12/10/2026)

- Outline how the API issues a signed session so the browser uploads directly to private S3.
- Identify the fields linking the session, document ID, and owner.

#### Tuesday (13/10/2026)

- Distinguish a file stored in S3 from a document submitted for processing.
- Identify the version and status fields in DynamoDB used to track the correct file.

#### Wednesday (14/10/2026)

- Outline how SQS delivers background work to a worker.
- Describe the statuses users need to see from processing through ready or failed.

#### Thursday (15/10/2026)

- Define the document ID, page number, and excerpt needed for a citation.
- Describe opening the cited page and checking access before showing it.

#### Friday (16/10/2026)

- Define the matching excerpt and page criteria for a sample PDF with a clear clause.
- Add a question that the document cannot support to check the response to missing evidence.

---
title: "Costs and cleanup"
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

## Estimate before running the lab

The core lab uses a text-layer PDF and source-only answers. S3, background processing and logs still record usage. Run OCR or AI only within approved scope, since pages and tokens affect cost. The presentation’s Calculator estimate is **USD 4.40/month** under its own assumptions. [Read the assumptions and compare with the Proposal estimate]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}})

For the core lab, record **one one-page PDF** and **two questions in source-only mode**. Track actual usage separately when you run an optional exercise.

| Item | Record during the lab |
| --- | --- |
| PDF upload and processing | Number of files, page count and final processing state. |
| OCR | Scanned page count and Textract evidence when available. Mark the result **unverified** if evidence is missing. |
| AI questions | Number of questions sent in AI mode. For cost reconciliation, use token counts from logs or reports you are authorized to view. |
| Lab environment | Runtime and resources left after the lab. Use the separate cost chapter for the monthly estimate. |

## Clean up the lab data

1. Save the evidence while you can still open the answer and its source. If you rated a test answer, withdraw the rating before deleting the conversation. Delete the saved AI conversation when authorized. The core lab’s source-only answers are kept in the session.
2. In **My documents**, check the filename and owner before deleting the **sample PDF**. Confirm that its entry disappears from the library.
3. If you submitted a support request or published a policy, identify the records by the test request reference and `LAB` policy ID. Handle them within your permissions and check the customer session before signing out. You can discard an unsent support draft.
4. For a separate lab stack, inventory its resources before requesting approval to clean up. Check possible retained S3 versions, tables, logs and alarms. A document disappearing from the UI is one checkpoint. Object-version, test-account and AWS resource removal require separate verification.

## Verify cleanup

- **UI:** The test document is absent from the correct account’s library. A test conversation was removed if it was created and authorized for deletion. The session is signed out.
- **Operations:** The authorized operator verifies the deletion job’s terminal status, S3 versions and delete markers within a proven ownership scope. Record complete cleanup when these checks are supported by evidence.
- **Cost:** Record actual exercise usage separately from assumptions. To reconcile an estimate, note OCR pages, requests and token assumptions. [See the cost model]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}})

[Next · Results and evidence]({{< relref "/5-Workshop/5.8-Evidence" >}})

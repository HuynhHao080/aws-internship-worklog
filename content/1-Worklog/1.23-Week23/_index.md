---
title: "Week 23 Worklog"
menuTitle: "Week 23 Worklog"
date: 2026-11-30
weight: 23
chapter: false
pre: " <b> 1.23. </b> "
---

## Weekly objectives {#week-23-objectives}

- Review the answer workflow and prepare to explain the assumptions behind the PolicyOS AI estimate.

## Work during the week {#tasks-for-the-week}

| Day | **Activity** | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Submit the architecture diagram and review the handover** <br> - Submit the XML diagram. Review the Worklog links, the bilingual Workshop and the estimate, then prepare to demonstrate citation navigation. | [30/11/2026](#monday-30112026) | 30/11/2026 | [Final Workshop]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) <br> [Submission package]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}}) |
| Wed | **Pin the release candidate** <br> - Connect the frozen candidate to the sign-in and citation cases in the handover. | [02/12/2026](#wednesday-02122026) | 02/12/2026 | [Related commit](https://github.com/HuynhHao080/aws-policy-assistant/commit/2403a6ed2054627f680e997bd5449f2b2b8f1d09) |
| Fri | **Record version-bound document submission** <br> - Trace how R6 records the verified S3 version and SHA-256 after upload. | [04/12/2026](#friday-04122026) | 04/12/2026 | [Related commit](https://github.com/HuynhHao080/aws-policy-assistant/commit/62ec56a5fc52014fbfb6a92b288366ca25b960e8) |
| Sat | **Attend the AWS re:Invent 2026 Watch & Build Party** <br> - Follow the Kiro session and the 90-minute full-stack build challenge at the AWS office in Ho Chi Minh City. | [05/12/2026](#saturday-05122026) | 05/12/2026 | [Event report and photos]({{< relref "/4-EventParticipated/4.6-Event6" >}}) |

## Weekly results {#week-23-achievements}

- Submitted the architecture diagram as XML on **30 November 2026** and reviewed the handover files.
- Linked the early-December releases to the test record, including R6 verification of the exact VersionId and SHA-256 before PDF processing.
- Attended the AWS re:Invent 2026 Watch & Build Party on **5 December 2026**.

[Cost estimate and assumptions]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}})

### Daily notes

#### Monday (30/11/2026)

I reviewed the links across the 24-week Worklog, both Workshop versions, the cost estimate and the submission files. For the presentation, I practiced going from an answer to its source page and highlighted passage.

I submitted the architecture diagram as XML that day. The final submission deadline was still 15 December 2026.

#### Wednesday (02/12/2026)

**Pin the release candidate.** I added the 2 December release candidate to the [records reviewed at the end of Week 22]({{< relref "/1-Worklog/1.22-Week22#sunday-29112026" >}}). For each check, I kept the application version and its scope. A citation result from an earlier release stays attached to that release so that readers can tell when a fresh check would be needed.

[Related commit](https://github.com/HuynhHao080/aws-policy-assistant/commit/2403a6ed2054627f680e997bd5449f2b2b8f1d09)

#### Friday (04/12/2026)

**Record version-bound document submission.** I reviewed how R6 binds a submission to the uploaded S3 version and its SHA-256. The API checks and records both so that processing uses the right object. If two uploads have the same filename, the saved version tells me which copy a passage came from.

[Related commit](https://github.com/HuynhHao080/aws-policy-assistant/commit/62ec56a5fc52014fbfb6a92b288366ca25b960e8)

#### Saturday (05/12/2026)

I attended the **AWS re:Invent 2026 Watch & Build Party** at the AWS office on the 26th floor of Bitexco. After covering Kiro highlights, the program moved into Build Time, a 90-minute challenge to build a full-stack application. I took away a practical idea: pick one core workflow first and leave enough time to test it end to end.

[Event report and photos]({{< relref "/4-EventParticipated/4.6-Event6" >}})

### Practice notes

#### Read test records alongside the estimate

For each case, record the environment, the observation and where to reopen its evidence. An expired-session example should identify which action was blocked and what the interface showed. For a pending PDF, record the current state and the next check. In the estimate, keep the traffic, OCR page and token assumptions together so that any change can be traced back to its input. [Cost estimate]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}})

#### Record the conditions next to the result {#record-the-conditions-next-to-the-result}

For handover I pair the outcome with the release, the synthetic account or fixture, and what the check expected. For an out-of-scope question, I want the actual source clause next to the saved response. I carry the same habit over to the estimate by showing the traffic and page assumptions.

{{< worklog-navigation >}}

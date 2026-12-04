---
title: "Week 18 Worklog"
menuTitle: "Week 18 Worklog"
date: 2026-11-01
weight: 18
chapter: false
pre: " <b> 1.18. </b> "
---

### Week 18 Objectives:

- Complete the administrator workflow from saving a draft through publishing and archiving a policy.
- Check customer access and how the application handles conflicting edits.

### Tasks for the Week:

| Day | **Activity** | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Fri | **Admin catalogue and policy editor** <br> - Add a paginated admin catalogue with search by policy ID, title, and category. <br> - Open a policy in the editor, save changes to a draft, and compare it with the published version. Customers continue to see the published content during editing. <br><br> **Policy publication and archiving** <br> - Check publishing, archiving, republishing, and discarding drafts. <br> - Verify that saving a draft keeps it private to administrators. Publishing makes the policy eligible for lookup. Archiving removes it from answer sources. <br><br> **Access and edit conflict checks** <br> - Review customer access checks for draft exclusion from the list, detail view, and search results. <br> - Test concurrent edits to the same policy. The application rejects a save based on an outdated revision and preserves the changes that were already saved. <br> - Record 16 passing HTTP checks on AWS. Editing, previews, and publication in the browser were checked separately on a local setup with test data. | 30/10/2026 | 30/10/2026 | [Admin workflow verification](https://github.com/HuynhHao080/aws-policy-assistant/blob/main/docs/admin-verification.md) |
| Sat | **FCAJ Community Day** <br> - Attend in person at Bitexco Financial Tower and follow talks on AWS Lambda Web Functions, Amazon SQS, and lessons from an internship project. <br> - Connect Lambda's role in handling web requests with how SQS moves work to background processing. | 31/10/2026 | 31/10/2026 | [Event report and photos]({{< relref "/4-EventParticipated/4.5-Event5" >}}) |

### Week 18 Achievements:

#### Friday (30/10/2026)

- Compare the draft with the published content in the editor. Customers continue to see the published version during editing.
- Check publish, archive, and republish transitions, including removal of archived policies from lookup.
- Record 16 passing AWS HTTP checks, including draft access restrictions and stale-edit protection. Browser UI checks used local test data.

#### Saturday (31/10/2026)

- Attend FCAJ Community Day and follow the AWS Lambda Web Functions, SQS, and internship project talks.
- Connect Lambda’s request handling with queues that hold work for background processing.

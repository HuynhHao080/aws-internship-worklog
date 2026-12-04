---
title: "Week 17 Worklog"
menuTitle: "Week 17 Worklog"
date: 2026-10-25
weight: 17
chapter: false
pre: " <b> 1.17. </b> "
---

### Week 17 Objectives:

- Review PDF access control, API checks, and browser results in their respective environments.
- Document the scope and result of a cited AI question on AWS TEST.

### Tasks for the Week:

| Day | **Activity** | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Wed | **Local PDF ownership and version checks** <br> - Check PDF access against the document owner. <br> - Verify that downloads return the S3 object version stored for the document. | 21/10/2026 | 21/10/2026 | [Test records]({{< relref "/8-PolicyAssistant" >}}) |
| Fri | **API/SDK and browser checks** <br> - Record the 19 passes from the B4 API/SDK run. <br> - Review browser results separately: the initial B5 run failed, and the B5-R7 follow-up recorded 10 passes. | 23/10/2026 | 23/10/2026 | [Test records]({{< relref "/8-PolicyAssistant" >}}) |
| Sat | **AI Pilot infrastructure setup** <br> - Deploy the AI Pilot infrastructure on AWS TEST with the feature switched off. <br> - Review deployment status ahead of the separate acceptance check on 25 October. | 24/10/2026 | 24/10/2026 | [AI Pilot acceptance record]({{< relref "/1-Worklog/1.26-PolicyAssistantPilot" >}}) |
| Sun | **Acceptance of a cited AI answer** <br> - Compare the sample refund answer with policy POL-001. The answer gave the correct 30-day window and cited the corresponding policy. <br> - The result covers the authorized test account and sample question recorded in the acceptance notes. | 25/10/2026 | 25/10/2026 | [AI Pilot acceptance record]({{< relref "/1-Worklog/1.26-PolicyAssistantPilot" >}}) |

### Week 17 Achievements:

#### Wednesday (21/10/2026)

- Review local PDF checks against account ownership.
- Verify that the download returns the stored S3 version for the document.

#### Friday (23/10/2026)

- Record the 19 API/SDK passes in B4.
- Preserve the initial B5 failure and the 10 B5-R7 passes as separate test runs.

#### Saturday (24/10/2026)

- Compare the AI Pilot infrastructure setup on AWS TEST with the recorded feature state.
- Identify October 24 as the infrastructure milestone with AI off before question acceptance.

#### Sunday (25/10/2026)

- Check the sample refund answer against the 30-day clause and POL-001 citation.
- Record the scope as the authorized test account and the question documented in the acceptance record.

---
title: "Week 17 Worklog"
menuTitle: "Week 17 Worklog"
date: 2026-10-25
weight: 17
chapter: false
pre: " <b> 1.17. </b> "
---

## Weekly objectives {#week-17-objectives}

- Review PDF access control, API checks, and browser results in their respective environments.
- Document the scope and result of a cited AI question on AWS TEST.

## Work during the week {#tasks-for-the-week}

| Day | **Activity** | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Wed | **Local PDF ownership and version checks** <br> - Check PDF access against the document owner. <br> - Verify that downloads return the S3 object version stored for the document. | [21/10/2026](#wednesday-21102026) | 21/10/2026 | [Test records]({{< relref "/8-PolicyAssistant" >}}) |
| Thu | **Consolidate the test handover** <br> - Line up the API record, the failed browser run, and the separate browser retest. | [22/10/2026](#thursday-22102026) | 22/10/2026 | [Handover records]({{< relref "/5-Workshop/5.7-PolicyAssistant" >}}) |
| Fri | **API/SDK and browser checks** <br> - Record the 19 passes from the B4 API/SDK run. <br> - Review browser results separately: the initial B5 run failed, and the B5-R7 follow-up recorded 10 passes. | [23/10/2026](#friday-23102026) | 23/10/2026 | [Test records]({{< relref "/8-PolicyAssistant" >}}) |
| Sat | **AI Pilot infrastructure setup** <br> - Deploy the AI Pilot infrastructure on AWS TEST with the feature switched off. <br> - Review deployment status ahead of the separate acceptance check on 25 October. | [24/10/2026](#saturday-24102026) | 24/10/2026 | [AI Pilot acceptance record]({{< relref "/1-Worklog/1.26-PolicyAssistantPilot" >}}) |
| Sun | **Acceptance of a cited AI answer** <br> - Compare the sample refund answer with policy POL-001. The answer gave the correct 30-day window and cited the corresponding policy. <br> - The result covers the authorized test account and sample question recorded in the acceptance notes. | [25/10/2026](#sunday-25102026) | 25/10/2026 | [AI Pilot acceptance record]({{< relref "/1-Worklog/1.26-PolicyAssistantPilot" >}}) |

## Weekly results {#week-17-achievements}

- Recorded the API/SDK results, the browser upload failure and the later browser retest separately. The retest recorded 10 passes.
- Checked one AWS TEST pilot question against the 30-day answer in POL-001. The result applies to that case and source.

[AI pilot acceptance record]({{< relref "/1-Worklog/1.26-PolicyAssistantPilot" >}})

### Daily notes

#### Wednesday (21/10/2026)

- Review local PDF checks against account ownership.
- Verify that the download returns the stored S3 version for the document.

#### Thursday (22/10/2026)

**Consolidate the test handover.** I put the API/SDK run, the first browser run and its later retest in order. The first browser run hit an upload problem and the retest recorded 10 passes. I kept both results so that the handover shows where the original path stalled. This entry records a review of saved evidence.

[Handover records]({{< relref "/5-Workshop/5.7-PolicyAssistant" >}})

#### Friday (23/10/2026)

- Record the 19 API/SDK passes in B4.
- Preserve the initial B5 failure and the 10 B5-R7 passes as separate test runs.

#### Saturday (24/10/2026)

- Compare the AI Pilot infrastructure setup on AWS TEST with the recorded feature state.
- Identify October 24 as the infrastructure milestone with AI off before question acceptance.

#### Sunday (25/10/2026)

- Check the sample refund answer against the 30-day clause and POL-001 citation.
- Record the scope as the authorized test account and the question documented in the acceptance record.

### Practice notes

#### Read the test records in order

| Test record | Recorded result |
|---|---|
| B4 API and SDK checks | 19 passed |
| First B5 browser run | Did not pass |
| B5-R7 browser retest | 10 passed in the retest |
| AWS TEST on 24 October | Pilot infrastructure preparation with AI still off |
| AWS TEST on 25 October | A sample question matched the 30-day clause in POL-001 |

The pilot result applies to the recorded question and source. [AI Pilot record]({{< relref "/1-Worklog/1.26-PolicyAssistantPilot" >}})

#### Keep the failed browser run in the record {#keep-the-failed-browser-run-in-the-record}

If upload stops after session creation and before the object reaches S3, that handoff is the place to inspect. API successes narrow down the problem, and the failed browser evidence preserves the actual path a user had taken.

{{< worklog-navigation >}}

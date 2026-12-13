---
title: "Week 19 Worklog"
menuTitle: "Week 19 Worklog"
date: 2026-11-08
weight: 19
chapter: false
pre: " <b> 1.19. </b> "
---

## Weekly objectives {#week-19-objectives}

- Check the PolicyOS AI release against CI results and artifacts verified on AWS.
- Check which policies are eligible as sources based on their effective dates and publication status.

## Work during the week {#tasks-for-the-week}

| Day | **Activity** | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Wed | **Review the early-November release baseline** <br> - Record the release and the workflows it covered before comparing the next update. | [04/11/2026](#wednesday-04112026) | 04/11/2026 | [Release records]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}}) |
| Thu | **Release and artifact verification** <br> - Review the CI results and confirm that CloudFront cache invalidation completed after the frontend update. <br> - Compare the deployed frontend files and Lambda packages with the verified artifacts. The November 5 policy validity release recorded 37 matching frontend files and six matching Lambda packages. <br><br> **Policy validity and draft isolation** <br> - Check the effective start and end dates in Vietnam time (UTC+7). Policies with future, expired, or invalid dates are excluded from lookup. <br> - Check that saving a draft leaves the published version in place. The application rechecks cited sources before saving an answer. | [05/11/2026](#thursday-05112026) | 05/11/2026 | [Release and handover record]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}}) <br> [Policy validity checks]({{< relref "/5-Workshop/5.7-PolicyAssistant/PolicyValidity" >}}) |
| Fri | **Review support-team handoff** <br> - Check assignment, handoff and internal notes within the support workflow. | [06/11/2026](#friday-06112026) | 06/11/2026 | [Support team handoff]({{< relref "/5-Workshop/5.7-PolicyAssistant/SupportTeam" >}}) |

## Weekly results {#week-19-achievements}

- Compared the release with policy effective dates in Vietnam time. The 5 November record lists 16 AWS API checks.
- Reviewed why customers continue to see the published version after a draft is saved, and which permissions support handoffs confer.

### Daily notes

#### Wednesday (04/11/2026)

**Review the early-November release baseline.** I used the 4 November release record as the starting point. I listed sign-in, private documents and published policies separately. That made it easier to explain later whether a change came from the application release or from a different policy being in effect.

[Release records]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}})

#### Thursday (05/11/2026)

- Compare CI, CloudFront invalidation, and the record of 37 frontend files and six Lambda packages for the release.
- Review effective dates in UTC+7 and verify that a private draft leaves the published source in place.
- The record shows 16 passing AWS API checks covering access, lookup, and draft saving.

#### Friday (06/11/2026)

**Review support-team handoff.** I reviewed how staff take ownership of a support request, hand it over and leave internal notes. I clarified that assignment in the support workflow does not grant access to a customer's private PDF. The handover for this update records 20 passing HTTP checks within its stated scope.

[Support team handoff]({{< relref "/5-Workshop/5.7-PolicyAssistant/SupportTeam" >}})

### Practice notes

#### Distinguish the application release from the active policy

The frontend files, Lambda packages and CloudFront invalidation identify the application release. Publication status and effective dates in Vietnam time identify the policy a customer can search. If a new draft changes an effective date while the old publication is still valid, check the policy version returned to the customer and compare its dates in UTC+7. Keep artifact comparisons and API test results as separate evidence.

#### Test around the effective date {#test-around-the-effective-date}

For a policy that starts on a known date, I would place one question before the local date changes and one after. I would keep publication status and the source version beside both results so a change can be traced to the effective date or to the version selected.

{{< worklog-navigation >}}

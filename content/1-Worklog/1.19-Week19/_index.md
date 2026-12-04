---
title: "Week 19 Worklog"
menuTitle: "Week 19 Worklog"
date: 2026-11-08
weight: 19
chapter: false
pre: " <b> 1.19. </b> "
---

### Week 19 Objectives:

- Check the PolicyOS AI release against CI results and artifacts verified on AWS.
- Check which policies are eligible as sources based on their effective dates and publication status.

### Tasks for the Week:

| Day | **Activity** | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Thu | **Release and artifact verification** <br> - Review the CI results and confirm that CloudFront cache invalidation completed after the frontend update. <br> - Compare the deployed frontend files and Lambda packages with the verified artifacts. The November 5 policy validity release recorded 37 matching frontend files and six matching Lambda packages. <br><br> **Policy validity and draft isolation** <br> - Check the effective start and end dates in Vietnam time (UTC+7). Policies with future, expired, or invalid dates are excluded from lookup. <br> - Check that saving a draft leaves the published version in place. The application rechecks cited sources before saving an answer. | 05/11/2026 | 05/11/2026 | [Release and handover record]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}}) <br> [Policy validity checks]({{< relref "/5-Workshop/5.7-PolicyAssistant/PolicyValidity" >}}) |

### Week 19 Achievements:

#### Thursday (05/11/2026)

- Compare CI, CloudFront invalidation, and the record of 37 frontend files and six Lambda packages for the release.
- Review effective dates in UTC+7 and verify that a private draft leaves the published source in place.
- The record shows 16 passing AWS API checks covering access, lookup, and draft saving.

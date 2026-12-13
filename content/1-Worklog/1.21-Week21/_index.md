---
title: "Week 21 Worklog"
menuTitle: "Week 21 Worklog"
date: 2026-11-22
weight: 21
chapter: false
pre: " <b> 1.21. </b> "
---

## Weekly objectives {#week-21-objectives}

- Review published-policy browsing and how administrators preview changes.

## Work during the week {#tasks-for-the-week}

| Day | **Activity** | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Policy browsing and comparison** <br> - Review how customers browse published policies. <br> - Compare the current and previous publications and review warnings about potentially conflicting time limits. | [16/11/2026](#monday-16112026) | 16/11/2026 | [Release record]({{< relref "/5-Workshop/5.7-PolicyAssistant/CurrentRelease" >}}) |
| Tue | **Staging preparation checks** <br> - Record 487 passing Python tests and 112 passing frontend tests locally. <br> - Review deployment permissions and which resources belong to staging before making AWS changes. | [17/11/2026](#tuesday-17112026) | 17/11/2026 | [Pilot readiness and local test evidence](https://github.com/HuynhHao080/aws-policy-assistant/blob/2403a6ed2054627f680e997bd5449f2b2b8f1d09/docs/aws/pilot-readiness.md#local-verification-record) |
| Fri | **Prepare the staging preflight** <br> - Check local tooling, the intended Region, and prerequisites for creating resources. | [20/11/2026](#friday-20112026) | 20/11/2026 | [AWS environment readiness]({{< relref "/5-Workshop/5.7-PolicyAssistant/AWSReadiness" >}}) |

## Weekly results {#week-21-achievements}

- Compared the conditions attached to two clauses before treating their different time limits as a conflict.
- The staging preparation record logs 487 local Python and 112 local frontend passes. The 20 November preflight identifies identity, permissions and resources to verify.

### Daily notes

#### Monday (16/11/2026)

- Review customer access to published policies and how administrators compare with the previous version.
- Use a timing disagreement between clauses to understand the purpose of conflict warnings.

#### Tuesday (17/11/2026)

- Record 487 Python and 112 frontend passes locally in staging preparation.
- Identify AWS access and resources that needed verification before deployment.

#### Friday (20/11/2026)

**Prepare the staging preflight.** I reviewed the 20 November staging preflight. The initial record covered the local tools, the proposed Region and what still needed checking about identity, permissions and artifact storage. I kept those prerequisites separate from permission to create resources in the target account.

[AWS environment readiness]({{< relref "/5-Workshop/5.7-PolicyAssistant/AWSReadiness" >}})

### Practice notes

#### Compare the claims in each policy source

If two sources give different deadlines, record the wording and the conditions of each, then check both effective dates. List the missing context if it is needed to decide which rule applies. This example was used to write staging expectations. Local test results, deployment permissions and resource checks belong to separate parts of the preparation.

#### Separate conflicting rules from different scopes {#separate-conflicting-rules-from-different-scopes}

Two time limits may both be correct if they apply to different situations. I would write down the conditions next to each source, such as product type or effective date. If the available evidence cannot settle which applies, both policies should remain visible with their own attribution.

{{< worklog-navigation >}}

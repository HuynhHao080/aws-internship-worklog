---
title: "Draft, review and publish a policy"
weight: 6
chapter: false
pre: " <b> 5.5.6. </b> "
---

## Prepare roles and a synthetic policy

Use a test environment approved for changes and roles authorized to draft, review and publish. Pick an unused test ID such as `LAB-WARRANTY` and use a separate customer account for comparison. Choose effective dates that cover the exercise. Mark the policy as synthetic to distinguish it from real material.

## Follow the publication states

1. In **Admin → Policies** (**Quản trị → Chính sách**), create a synthetic entry such as “Sample warranty requests are accepted within 30 days of purchase,” then save the draft.
2. In the customer session, search **Shared policies** (**Chính sách chung**) for the test ID. Check that the draft is absent. If editing an already published test policy, check that the current version remains visible.
3. Return to the saved draft and choose **Submit for review** (**Gửi duyệt**). Use the approved review role to select **Approve draft** (**Duyệt bản nháp**). Review the ID, content and effective dates before selecting **Publish approved version** (**Công bố bản đã duyệt**).
4. Refresh the customer list and open the exact test ID. Check the effective version and read the underlying clause. To check the assistant, select this policy as the source and use source-only mode.
5. After the exercise, the authorized operator handles the test policy according to the cleanup plan. If unpublishing is within scope, confirm its absence in the customer session.

![The admin editor shows that LAB-WARRANTY is a saved, unpublished draft](/aws-internship-worklog/images/policy-assistant/workshop-local/06-policy-saved-draft.png)

*Local capture with simulated data. The admin editor shows **LAB-WARRANTY** as a saved draft awaiting publication.*

![A customer opens the effective LAB-WARRANTY policy and its sample warranty clause](/aws-internship-worklog/images/policy-assistant/workshop-local/07-policy-effective-customer.png)

*In the same simulated exercise, the customer opens **LAB-WARRANTY** after publication and sees the effective date and 30-day clause.*

| State | Expected checkpoint |
| --- | --- |
| Draft saved, in review or approved | The draft is not yet the version served to customers. |
| Published and effective | The customer can open the exact test policy and read the approved content. |
| Unpublished | Check again in the customer session and record the time of the change. |

[Next · Monitoring and troubleshooting]({{< relref "/5-Workshop/5.6-Operations" >}}) · [Review policy effective dates]({{< relref "/5-Workshop/5.7-PolicyAssistant/PolicyValidity" >}}) · [Evidence for the five SS1 workflows]({{< relref "/5-Workshop/5.8-Evidence#compare-the-five-business-workflows" >}})

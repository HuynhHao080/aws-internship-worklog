---
title: "Rate a saved answer"
weight: 4
chapter: false
pre: " <b> 5.5.4. </b> "
---

## Prerequisite

Use a synthetic answer **already saved on the server** and owned by your test account. The source-only answer from 5.5.2 is stored for the current session and has no rating controls. If you do not have a saved test answer, use the [SS1 test records](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TESTING.md) to follow the recorded workflow.

## Steps and checkpoints

1. Open **Conversation history** (**Lịch sử hỏi đáp**), select the saved answer and check the cited clause before rating.
2. Select **Helpful** (**Hữu ích**). Wait for **Đã ghi nhận: hữu ích**, then reopen the same answer to check the saved rating.
3. To change the rating, select **Not helpful** (**Chưa hữu ích**), choose a reason and select **Send feedback** (**Gửi đánh giá**). Check the displayed reason. Use **Retract rating** (**Rút đánh giá**) to clear the test rating.
4. If your approved role can view **Admin → AI quality** (**Quản trị → Chất lượng AI**), review the aggregate in the test environment. Check the rating on the specific answer first because aggregate counts can include other runs.

| Observation | How to record the result |
| --- | --- |
| The saved rating is visible when reopening the answer | The rating is attached to that answer. Record the timestamp and displayed state. |
| An answer has a citation or is rated helpful | Record user feedback separately from whether the source supports the answer. Use the checks in 5.5.2 for the latter. |
| Saving is rejected or rate limited | Record the message and stop. Record a pass once the saved rating is visible. |

![The sample answer in history with its saved Helpful rating](/aws-internship-worklog/images/policy-assistant/workshop-local/04-answer-feedback.png)

*Local capture with simulated data. The **Helpful** rating remains visible when the sample answer is reopened from history.*

[Next · Create a support request]({{< relref "/5-Workshop/5.5-Exercises/Support" >}}) · [Back to the labs]({{< relref "/5-Workshop/5.5-Exercises" >}})

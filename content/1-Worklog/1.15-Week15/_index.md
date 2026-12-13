---
title: "Week 15 Worklog"
menuTitle: "Week 15 Worklog"
date: 2026-10-11
weight: 15
chapter: false
pre: " <b> 1.15. </b> "
---

## Weekly objectives {#week-15-objectives}

- Outline Cognito sign-in and how the API authenticates requests.
- Define user, administrator, and PDF ownership boundaries for test planning.

## Work during the week {#tasks-for-the-week}

| Day | **Activity** | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Cognito sign-in flow** <br> - Map the sign-in flow from the app to Cognito and back through the callback. <br> - Mark where the browser sends the JWT and where API Gateway validates it before forwarding the request to Lambda. | [05/10/2026](#monday-05102026) | 05/10/2026 | [Sign-in and access control]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| Tue | **Customer and administrator permissions** <br> - List the actions each role needs: customers search policies and manage their own PDFs, while administrators manage policy publication. <br> - Identify which actions require a backend role check even when the admin controls are hidden in the interface. | [06/10/2026](#tuesday-06102026) | 06/10/2026 | [Sign-in and access control]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| Wed | **PDF ownership checks** <br> - Describe the access cases with two accounts. Account A should be able to open its own document, while account B should be denied access to the same document. <br> - Identify the data used for the check: the JWT identity and the document's stored owner. | [07/10/2026](#wednesday-07102026) | 07/10/2026 | [Sign-in and access control]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| Thu | **AWS for Software & Financial Services Companies Day** <br> - Attended the event at Sheraton Saigon Grand Opera Hotel. The program covered AI in software development and offered workshops on Kiro and Amazon Bedrock AgentCore. | [08/10/2026](#thursday-08102026) | 08/10/2026 | [Event report and photos]({{< relref "/4-EventParticipated/4.4-Event4" >}}) |
| Fri | **Access control test plan** <br> - List expected results for an API call without a session, a customer requesting an admin action, and an account requesting another user's PDF. <br> - Add a positive case for an authorized user opening their own PDF. | [09/10/2026](#friday-09102026) | 09/10/2026 | [Sign-in and access control]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |

## Weekly results {#week-15-achievements}

- Designed paired access checks for the owner and another account requesting the same PDF.
- Added missing-session and incorrect-role cases, with a denial criterion that also checks for private content in the response.

### Daily notes

#### Monday (05/10/2026)

- Trace the browser redirect to Cognito and the callback to the application.
- Identify where API Gateway checks the JWT before forwarding the request to Lambda.

#### Tuesday (06/10/2026)

- Map customer policy and PDF actions and administrator publication actions to their roles.
- Identify backend role checks that still apply when the interface hides admin controls.

#### Wednesday (07/10/2026)

- Compare account A opening its document with account B requesting the same PDF.
- Use the JWT identity and stored owner to define the expected access decision.

#### Thursday (08/10/2026)

- Attend the AWS event for software and financial services companies at Sheraton Saigon.
- Relate the Kiro and Bedrock AgentCore sessions to building and operating AI applications.

#### Friday (09/10/2026)

- Outline cases for missing sessions, wrong roles, and another account’s document.
- Include a positive control in which an authorized account accesses its own document.

### Practice notes

#### Four API access cases

Keep the PDF the same for accounts A and B so the caller is the only change. The expected results were defined during design.

| Case | Expected result |
|---|---|
| A signed-out user requests a private PDF | The API requires a valid session |
| Account A requests its own PDF | The API allows access |
| Account B requests the same PDF | The API denies access to A's file |
| A customer attempts to publish a policy | The API requires administrator access |

Keep the successful owner request as a control. For denied requests, check the response for exposed document content.

#### Read beyond the status code {#read-beyond-the-status-code}

For the cross-account case, I would check the response body as well as the status. A rejection that exposed a private filename or excerpt would still fail the test. The owner's successful request is the control that confirms I picked the right document and route.

{{< worklog-navigation >}}

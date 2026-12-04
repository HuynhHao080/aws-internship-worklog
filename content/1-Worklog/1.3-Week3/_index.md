---
title: "Week 3 Worklog"
menuTitle: "Week 3 Worklog"
date: 2026-07-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

- Distinguish authentication from authorization and understand what IAM users, groups, policies and roles do.
- Read a basic IAM policy and understand how IAM roles provide temporary credentials.
- Learn how to apply least privilege and protect accounts with MFA.

### Tasks for the Week:

| Day | Activity | Start Date | Planned Completion | Reference Material |
| --- | --- | --- | --- | --- |
| Tue | **Authentication and authorization** <br> - Review how IAM manages identities, authentication and access to AWS resources. <br> - Distinguish an individual IAM user from a group whose members share the permissions assigned through a policy. | 14/07/2026 | 14/07/2026 | [Introduction to IAM](https://000002.awsfcaj.com/1-introduction/) <br> [IAM Groups and Users](https://000002.awsfcaj.com/1-introduction/1.1-group-user/) |
| Wed | **Reading IAM policies** <br> - Read a JSON policy. Identify `Effect` as the allow or deny decision, `Action` as the operation, `Resource` as the target and `Condition` as an additional requirement. <br> - Review which identities can have a policy attached: users, groups and roles. Check its scope against the permissions the task requires. | 15/07/2026 | 15/07/2026 | [IAM Policy](https://000002.awsfcaj.com/1-introduction/1.2-iam-policy/) |
| Thu | **IAM roles and temporary credentials** <br> - Review when roles grant temporary access to users, AWS services or users from another account. <br> - Read how temporary credentials expire and how a trust policy determines who can assume a role. | 16/07/2026 | 16/07/2026 | [IAM Role](https://000002.awsfcaj.com/1-introduction/1.3-iam-role/) |
| Fri | **AWS account security** <br> - Review the guidance on protecting the root account with a strong password and MFA and reserving it for tasks that require it. <br> - Review how IAM grants permissions at the user or resource level to apply least privilege. | 17/07/2026 | 17/07/2026 | [Core IAM features](https://000002.awsfcaj.com/1-introduction/#core-iam-features) <br> [Root user management](https://000002.awsfcaj.com/1-introduction/#root-user-management) |

### Week 3 Achievements:

#### Tuesday (14/07/2026)

- Distinguish authentication, which identifies the caller, from authorization, which determines allowed actions.
- Explain how an IAM group assigns a common set of permissions to multiple users.

#### Wednesday (15/07/2026)

- Read a policy by effect, action, resource, and condition.
- Check least privilege by matching the required action to the specific resource it needs.

#### Thursday (16/07/2026)

- Distinguish who can assume a role from what the role can do after it is assumed.
- Recognize that temporary credentials expire and can support services using an AWS role.

#### Friday (17/07/2026)

- Connect MFA to root-account protection and least privilege to limiting everyday access.
- Identify routine tasks that can use a suitably authorized identity.

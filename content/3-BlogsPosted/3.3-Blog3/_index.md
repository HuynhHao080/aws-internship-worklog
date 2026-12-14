---
title: "The AI cited the right PDF page. Did it apply the right rule?"
lastmod: 2026-12-14
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

Published December 14, 2026 · [Read the post in AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/posts/2370440450387580)

In a PolicyOS AI test on **November 27, 2026**, the answer cited page 2 of an 11-page policy PDF. The next day, I checked that I could open the highlighted passage and view the full page. That raised another question. If a page contains both a rule and an exception, how can I check that the answer applied the correct one? [Workshop evidence]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

## Citations and rule checks answer different questions

A citation directs readers to a passage they can inspect. The AWS article introduces **Automated Reasoning checks** in Amazon Bedrock Guardrails. This approach expresses conditions as logical rules and evaluates the answer against those rules. The result depends on which conditions the policy encodes. [Original AWS article](https://aws.amazon.com/blogs/machine-learning/how-automated-reasoning-checks-in-amazon-bedrock-transform-generative-ai-compliance/)

## What does Automated Reasoning check?

The AWS article describes four stages. A designer encodes the policy as variables and rules. The service translates the question and answer into statements a checker can evaluate. A reasoning engine checks them against the rules and returns a finding that the application can use to display the answer, ask for clarification, or escalate. Translating language and checking logic serve different purposes. [Amazon Bedrock Guardrails documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-automated-reasoning-checks.html)

![Four stages from policy encoding through verification findings](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/04/15/ML-20725-image-2.png)

*Figure 2 from the AWS Machine Learning Blog. Verification is grounded in the encoded policy.*

## From the AWS example to a shop return policy

The reference architecture retrieves relevant documents and rules, generates a checklist, and verifies its items before storing the result. In the Amazon Logistics example, one layer extracts engineering parameters from proposals and a verification layer evaluates them against modeled rules. A shop could explore the same division of responsibilities with a narrower policy.

![Reference architecture for Bedrock compliance checks](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/04/15/ML-20725-image-3-1.png)

*Figure 3 from the AWS Machine Learning Blog. The diagram depicts AWS’s reference architecture.*

| Illustrative case | Expected behavior |
| --- | --- |
| Standard item bought three days ago | Check the conditions of the seven-day exchange policy. |
| Engraved item bought three days ago with no manufacturing defect | Apply the engraving exception and point to the supporting clause. |
| Engraved item used for three days with defect status unknown | Ask about the defect and purchase date before deciding. |

I would record the rule version, facts evaluated, and source passage for each case. An incomplete policy can still produce an answer consistent with the rules it contains. Tests therefore need to check both the encoded rules against the source and the answer against those rules.

## An illustrative return policy

Suppose a shop allows exchanges within seven days, with an exception for engraved products, which can only be exchanged for a manufacturing defect. An answer could cite the right page and still approve an exchange based only on the item being bought three days ago. I would add a test to see whether the system asks about a defect when the customer says the item was engraved.

PolicyOS AI has a recorded test for opening a PDF citation. The example above is how I would expand the test questions to check whether an answer applies the exception.

## Separating user-provided facts from model conclusions

In the illustrative returns policy, “I used it for three days” establishes time in use. The policy starts its clock on the purchase date. If the system fills in “purchased three days ago,” it introduces an assumption before evaluating the rules. I would record the **purchase date**, **whether the item was engraved**, and **whether a manufacturing defect was confirmed** separately. Unknown facts would remain unknown so the application can ask a targeted question.

I would also record the policy version and the page containing the clause. If the policy changes, a test needs the version applicable to the transaction. An explanation should tell the reader which condition determined the outcome and let them open the source passage.

## How I would test with a sample document

1. Create an illustrative PDF with a general clause and an exception in separate passages.
2. Write questions in pairs and change one fact per pair. For instance, keep the item and purchase date fixed, but change whether a defect has been confirmed.
3. Add questions with missing facts and questions outside the policy’s scope. Record whether the system should answer, clarify, or refer each question to a staff member.
4. Score citation navigation, rule application, and handling of missing facts separately. Record the input and result so the test can be repeated when the policy version changes.

| Observed result | Where I would begin investigating |
| --- | --- |
| The answer is reasonable but cites the wrong page | Check the mapping from passage to page number. |
| The citation is correct but the answer skips the exception | Check which facts were extracted and which rule was evaluated. |
| The answer identifies the exception but assumes a purchase date | Check detection of missing facts and the clarification prompt. |

The recorded PolicyOS AI test confirmed that a user could open page 2. The cases above are proposed follow-up tests. They distinguish source retrieval problems from rule application problems, which helps identify where to look first when an answer is wrong.

## Testing a policy change

I would increase the difficulty with two versions of the same sample PDF. Version A allows a seven-day exchange window. Version B extends it to ten days from an explicit effective date. The sample policy states that a sale follows the version in force on its purchase date. The engraved-item exception remains unchanged. For two standard items brought in on day eight, I would place the purchase dates on opposite sides of the effective date. Under the sample rules, the expected answers differ and should cite the applicable versions.

The challenge is that the two PDFs contain very similar passages. A system that retrieves a semantically relevant passage might choose the wrong policy version. I would record the cited version and page alongside the rule-check result. If an answer fits version B but the customer purchased under version A, the team can find whether the mistake happened during version selection or later.

## When should the assistant answer, clarify, or hand off?

I would classify outputs by the action the user receives. If the relevant facts and clause are available, give a brief answer with the source passage. If the purchase date or defect status is unclear, ask for the detail that changes the decision. If two clauses conflict and the policy gives no precedence rule, the interface can show both passages and hand the case to staff. The user can still act on the information the system has found.

| Hypothetical case | Expected action | Evidence to capture |
| --- | --- | --- |
| Purchase before the effective date, exchange requested on day eight | Apply version A and explain its time limit | Purchase date, version A ID, clause page |
| Purchase after the effective date, exchange requested on day eight | Evaluate the remaining conditions of version B | Purchase date, version B ID, clause page |
| The customer says they bought it “recently” | Ask for the purchase date before choosing a version | Missing fact and clarification question |
| Two clauses in the applicable version conflict | Hand off to staff and preserve both citations | Relevant passages and reason for review |

I would count correct version selection, correct use of exceptions, and appropriate clarification separately. A single score could hide regressions. For instance, citation accuracy might improve while the assistant misses more exceptions. Keeping the measures distinct makes it easier to explain what changed for the user.

## What I took back to PolicyOS AI

The SS1 acceptance case F1 illustrates why the clause and its conditions matter as much as the citation. The original PDF contained a 30-day invoice condition, and the application reported insufficient evidence for a claim filing deadline. A separate control PDF stated a 30-day filing deadline, and that case verified the citation to page 1. Automated Reasoning is the extension explored in the article. [SS1 matrix, requirement 10](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv).

## References

- Nafi Diallo, Adewale Akinfaderin, Aishwarya Natarajan (April 16, 2026). [How Automated Reasoning checks in Amazon Bedrock transform generative AI compliance](https://aws.amazon.com/blogs/machine-learning/how-automated-reasoning-checks-in-amazon-bedrock-transform-generative-ai-compliance/).

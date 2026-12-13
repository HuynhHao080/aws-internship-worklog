---
title: "Results and evidence"
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

## Attribute results to the right environment

| Record | What it establishes |
| --- | --- |
| Workshop sample PDF | One page contains a **30-day** clause. That is the expected source for section 5.5.2. |
| Public R7-RC2 | The deployment record covers guest and `/health` smoke checks and a strict SS1 comparison of **60/63**. |
| Separate SS1 acceptance environment | **63/63 passed** at commit `8d52458`. The record includes authenticated browser use, citation navigation, OCR, DLQs, Recovery and SNS email delivery. |

The original SS1 F1 was correctly refused because its source did not state a filing deadline. A separate control case used an explicit **30-day** clause. A date or number accompanied by a citation only passes when the source supports the answer.

[Deployment records](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/DEPLOYMENT.md) · [SS1 matrix](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv) · [Dated evidence table]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop#9-verification-evidence" >}})

## Compare the five business workflows

SS1 acceptance at commit `8d52458` recorded passes for these five workflows. When you repeat a lab, record your own account role, environment and run time.

| Workflow | Observation to capture |
| --- | --- |
| [PDF upload and processing]({{< relref "/5-Workshop/5.5-Exercises/UploadPdf" >}}) | The owner can open the extracted text of the correct PDF once it is ready. |
| [Answers and citations]({{< relref "/5-Workshop/5.5-Exercises/Citations" >}}) | The answer matches the clause and opens the right file and page. Insufficient evidence is reported for out-of-scope questions. |
| [Answer feedback]({{< relref "/5-Workshop/5.5-Exercises/Feedback" >}}) | The rating stays attached to the selected answer when reopening it. |
| [Support request]({{< relref "/5-Workshop/5.5-Exercises/Support" >}}) | The customer reviews the text and consents before submission. Staff can see the shared content. |
| [Policy publication]({{< relref "/5-Workshop/5.5-Exercises/Publication" >}}) | Customers cannot see the draft. They can open the approved clause after publication and when it is effective. |

Mark each result **passed**, **failed** or **not run**. Include the observation and its source. Local captures illustrate the PDF steps. SS1 deployment results come from the AWS acceptance record.

## Pick evidence for the point you need to show

| Point | Evidence |
| --- | --- |
| The stack was deployed | [CloudFormation status](/aws-internship-worklog/images/policy-assistant/ss1-console/a1-stack-status.jpg) and the deployment record for the environment and revision. |
| Follow the lab using the exact sample PDF | [Ready and page 1 text](/aws-internship-worklog/images/policy-assistant/workshop-local/01-sample-pdf-ready.png) · [30-day citation](/aws-internship-worklog/images/policy-assistant/workshop-local/02-sample-pdf-citation.png) · [Insufficient evidence](/aws-internship-worklog/images/policy-assistant/workshop-local/03-sample-pdf-insufficient-evidence.png). Local captures with simulated sign-in and document processing. |
| The app can display PDF text | [Text viewer](/aws-internship-worklog/images/policy-assistant/ss1-browser/extracted-document.png) from the SS1 `policy-standard` case. |
| A citation opens the supported passage | [Highlighted page and passage](/aws-internship-worklog/images/policy-assistant/ss1-browser/citation-preview.png) from the SS1 `filing-window-clarified` case. |
| Conversation history on mobile | [Mobile history capture](/aws-internship-worklog/images/policy-assistant/ss1-browser/mobile-history.png) from the authenticated acceptance session. |
| Dead-letter handling and alarms | [Redrive settings](/aws-internship-worklog/images/policy-assistant/ss1-console/a4-sqs-redrive.jpg), [CloudWatch history](/aws-internship-worklog/images/policy-assistant/ss1-console/a8-cloudwatch-alarm-history.jpg) and runtime entries in the SS1 matrix. |

When adding a screenshot to slides, record **the environment, the observation shown by the capture, and the related acceptance case**. For example, CloudWatch history confirms an alarm state change and an SNS action. Mailbox receipt is backed by a separate confirmation.

### Optional labs and OCR

- See the [saved rating]({{< relref "/5-Workshop/5.5-Exercises/Feedback" >}}), [support draft]({{< relref "/5-Workshop/5.5-Exercises/Support" >}}) and [two publication states]({{< relref "/5-Workshop/5.5-Exercises/Publication" >}}) in local screenshots with simulated data.
- For OCR, use the [page-by-page checkpoints]({{< relref "/5-Workshop/5.5-Exercises/Validation#ocr" >}}) and SS1 matrix requirements 10, 19 and 53 for answer grounding, Textract execution and OCR fallback.

## Read one recorded result end to end

| Checkpoint in 5.5.1–5.5.2 | Observation from the local run |
| --- | --- |
| Open the extracted text | `policyos-warranty-sample.pdf` is **Ready** and shows **page 1 of 1** with “Warranty returns are accepted within 30 days.” |
| Supported question | With **Selected PDFs only**, the citation opens the exact file, page 1 and the **30-day** clause. |
| Out-of-scope question | With the same PDF and source-only mode, the overnight delivery fee question returns **Insufficient evidence**. |

These observations correspond to the three sample PDF images listed above. Record your lab result in the order **input → observation → evidence**. If you use the saved captures, label the result as a walkthrough from recorded evidence.

## SS1 demo video {#video-demo-ss1}

This recording from the SS1 acceptance environment is reproduced from the [published handover package](https://github.com/HuynhHao080/aws-policy-assistant/releases/tag/fcaj-2026-handover). It can be replayed during a presentation without signing in or sending another question.

<video controls playsinline preload="metadata" aria-label="PolicyOS AI SS1 acceptance demo video" width="960" style="max-width: 100%; height: auto;">
  <source src="/aws-internship-worklog/workshop/policyos-ss1-demo.webm" type="video/webm">
</video>

[Open or download the WebM video](/aws-internship-worklog/workshop/policyos-ss1-demo.webm)

## Use the evidence in the presentation

Open the [5–7 minute demo script]({{< relref "/5-Workshop/5.7-PolicyAssistant/Demo" >}}), the sample PDF, the diagram and the Console captures from sections 5.3 and 5.6. For a new lab run, record the environment, filename, answer mode, source page, clause and observed result.

[Final submission documents]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}})

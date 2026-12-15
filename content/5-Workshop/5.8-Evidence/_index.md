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

## Follow-up on the acceptance environment on 15 December 2026 {#grounding-followup}

- **Samsung, drop damage within the replacement period.** The app explained that the **14-day window after first valid activation** applies to damage covered by the warranty. I opened **page 3** to check the time condition and **page 2** to verify the exclusion for drops, impacts or pressure. [Answer and both citations](/aws-internship-worklog/images/policy-assistant/grounding-followup/samsung-result.jpg).
- **AppleCare+, fixed battery replacement deadline.** The first attempt returned HTTP 502. The targeted recheck reported insufficient evidence and gave no fixed number of days. [Recheck response](/aws-internship-worklog/images/policy-assistant/grounding-followup/applecare-insufficient-evidence.jpg).

These two queries were checked on the SS1 acceptance environment after an API Lambda update. The historical **63/63** result above remains associated with commit `8d52458`, and the reported scope of public R7-RC2 is unchanged. [Source change and verification](https://github.com/HuynhHao080/aws-policy-assistant/blob/748b9dbb50fd327d015b5afbc3755f2cb0d47e22/docs/fcaj/final-submission/GROUNDING-FOLLOWUP.md).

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

## Workshop demo video {#video-demo-ss1}

This **6:33** video demonstrates how PolicyOS AI links results back to the original clauses for verification. The Samsung and AppleCare+ exercises use a simulated local API and source-only lookup. The exercises make no calls to Amazon Bedrock. The later sections review the acceptance evidence and explain the AWS flow using the [original SS1 diagram]({{< relref "/5-Workshop/5.3-Architecture" >}}). Vietnamese narration includes Vietnamese and English subtitles.

<video controls playsinline preload="metadata" poster="/aws-internship-worklog/workshop/policyos-workshop-defense-demo-cover.jpg" aria-label="PolicyOS AI demo · Returns and warranty policies" width="960" style="max-width: 100%; height: auto;">
  <source src="/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4" type="video/mp4">
  <track kind="captions" src="/aws-internship-worklog/workshop/policyos-workshop-defense-demo.vi.vtt" srclang="vi" label="Tiếng Việt">
  <track kind="subtitles" src="/aws-internship-worklog/workshop/policyos-workshop-defense-demo.en.vtt" srclang="en" label="English" default>
</video>

| Time | Topic |
| --- | --- |
| [0:00](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=0.000) | Welcome and introduction |
| [0:20](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=20.208) | Start with Samsung |
| [0:48](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=48.875) | Ask and verify page 3 |
| [1:31](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=91.500) | AppleCare+: check the battery threshold |
| [2:27](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=147.708) | AppleCare+: read the fee table |
| [3:02](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=182.417) | Samsung: check the exclusion |
| [3:54](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=234.083) | When the source is insufficient |
| [4:12](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=252.333) | Check history and clean up |
| [4:39](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=279.875) | Read the acceptance evidence |
| [5:38](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=338.458) | AWS architecture and recap |
| [6:20](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4#t=380.917) | Thanks and practice materials |

The practice uses both original PDFs from the official websites, all 22 pages intact. Check the applicable edition and cited PDF page before applying a clause. The video uses source-only lookup in the real app interface with simulated local services. The historical AWS recording is linked separately.

- **Samsung Vietnam · 10 pages** · [Original PDF](https://images.samsung.com/is/content/samsung/assets/vn/support/Warranty_policy_before_Nov20.2026.pdf) · Archived edition dated 1 March 2025. Open **PDF page 3**, section 2(ii)(a). [Samsung warranty policy page](https://www.samsung.com/vn/support/warranty/)
- **AppleCare+ Vietnam · 12 pages** · [Original PDF](https://www.apple.com/legal/sales-support/applecare/applecareplus/2610/261028_applecareplus_vn.pdf) · For plans purchased from 28 October 2026. Open **PDF page 2**, section 2.1. [AppleCare+ edition list](https://www.apple.com/legal/sales-support/applecare/applecareplus/vn/)

[Download the MP4](/aws-internship-worklog/workshop/policyos-workshop-defense-demo.mp4).

Synthetic male narration **Thái Sơn** by [VieNeu-TTS v3 Turbo](https://huggingface.co/pnnbao-ump/VieNeu-TTS-v3-Turbo).

### AWS acceptance recording {#ss1-live-recording}

This **30-second, silent** recording shows a citation opening page 1 of the test PDF `filing-window-clarified`. The clause sets a **30-day** deadline to submit a refund request. This is the control case with an explicit filing deadline. The matrix above records the results of the separate acceptance run.

<video controls playsinline preload="metadata" width="960" style="max-width: 100%; height: auto;" aria-label="AWS recording, opening the citation on page one">
  <source src="/aws-internship-worklog/workshop/policyos-ss1-demo.webm" type="video/webm">
</video>

[Open the clip directly](/aws-internship-worklog/workshop/policyos-ss1-demo.webm).


## Practice with the original PDFs {#thu-voi-pdf-goc}

Download both PDFs linked above. Under **My documents**, upload each file, wait until it is **Ready**, then choose **Ask from this PDF** on the matching row.

1. **Samsung · Time window.** Ask how many days are available for replacement in an eligible mobile-device case and what starts the clock.
2. **Samsung · Exclusion.** Assume a phone is still within 14 days but its screen cracked after a drop. Find the clause for damage from external impact.
3. **AppleCare+ · Battery threshold.** Find the built-in battery threshold, then compare **79%** and **80%** for the same device with an active plan.
4. **AppleCare+ · Fee table.** Open page 4 and read across the rows for iPhone front-only damage and other accidental damage.
5. **Missing source.** Select the Apple PDF and ask for the practice-room Wi-Fi password. Check the result and whether any citation appears.

<details>
<summary>Check your results</summary>

- **Samsung, page 3 of 10 · section 2(ii)(a).** In an eligible case, the replacement window is 14 days from the first valid activation.
- **Samsung, page 2 of 10 · section 1.2(ii)(b).** External impact, such as a drop that cracks the screen, falls outside the scope of this edition. Check that exclusion even within the time window.
- **AppleCare+, page 2 of 12 · section 2.1.** 79% meets the battery threshold. 80% does not. A valid claim and an active plan are also required.
- **AppleCare+, page 4 of 12 · section 2.4.** This edition lists **VND 799,000** for front-only damage and **VND 2,649,000** for other accidental damage. In the demo, the citation locates the page and the amounts are checked against the original table.
- **Missing source.** The app reports **Insufficient information** and shows no citation.

</details>

Record the **filename, page and clause**. When passages cover different situations, check each passage’s conditions before drawing a conclusion.

## Check a citation yourself {#tu-kiem-dan-nguon}

Pause at **Read the acceptance evidence**. The question asks how long a customer has to submit a request. The document mentions 30 days in an invoice condition. Decide what you would report before opening the evidence below.

<details>
<summary>Compare the three recorded cases</summary>

| Case | What can be concluded |
| --- | --- |
| Original F1 · SS1 acceptance record | The 30 days apply to the invoice condition. The source does not state a submission deadline, so insufficient evidence is the appropriate result. |
| Sample PDF · local lab | Page 1 contains the explicit 30-day rule. Open the citation and check the full sentence. |
| C1 · SS1 acceptance record | The supporting clause on page 2 specifies **7 business days**. Keep the time unit in the answer. |

</details>

[Read the acceptance comparison in the proposal]({{< relref "/2-Proposal" >}}).

## Use the evidence in the presentation

Open the [5–7 minute demo script]({{< relref "/5-Workshop/5.7-PolicyAssistant/Demo" >}}), the sample PDF, the diagram and the Console captures from sections 5.3 and 5.6. For a new lab run, record the environment, filename, answer mode, source page, clause and observed result.

[Final submission documents]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}})

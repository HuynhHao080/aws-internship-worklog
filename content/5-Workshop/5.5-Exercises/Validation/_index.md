---
title: "Check permissions and AI mode"
weight: 3
chapter: false
pre: " <b> 5.5.3. </b> "
---

## Check visibility across accounts

1. In the first browser profile, sign in as test account A. Open A’s PDF and read page 1 to confirm the lab is using the intended document.
2. In the second profile, sign in as test account B. Confirm the active account, then check **My documents** and the source picker. Record whether A’s PDF appears in either place.
3. Compare this with the API authorization result in the [SS1 acceptance matrix](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv). The UI establishes what B can see. The API case records an actual cross-account denial. A solo participant can operate both test accounts in separate browser profiles.

## Try AI mode with a spending allowance

From the sample PDF, open **Ask from this PDF**, turn off **Extract sources without AI** and submit one question about the warranty period. Verify **30 days**, **page 1** and the matching clause. If the connection is interrupted, check history before deciding whether to submit another question.

Attribute the result to the environment you used. Section 5.5.2 used the source-only mode and this lab uses AI.

## Check OCR page by page {#ocr}

Start with the recorded case in the [SS1 matrix, requirements 19 and 53](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/fcaj/final-submission/TRACEABILITY.csv). The sample in 5.5.1 has a text layer. The separate two-page scanned PDF case includes evidence of a real Textract job.

1. **Compare the page image and extracted text.** Open the correct PDF in **View text**. Check the electronics exclusion on page 1 and the maximum processing time of **5 business days** on page 2.
2. **Check the answer against its citation.** For an approved AI question, check that the timing answer cites page 2 and the exclusion answer cites page 1. Missing negation, changing **business days** to **days**, or citing the wrong page fails that check.
3. **Record three results separately.** Record Textract evidence tied to the document and version when available to the operator, extracted-text fidelity by page, and answer fidelity with citations. If you only review existing evidence or check extracted text, mark the AI step as not run for your exercise.

## Verify the two layers of access

| Case | Expected |
| --- | --- |
| A opens A’s PDF | A can read the text and open its citation in the selected scope. |
| B opens B’s library | A’s private PDF is absent. Record UI visibility separately from the API denial documented in SS1. |
| Reopen a saved AI answer | The authorized account can open its own history and follow the saved answer to the source page. |

[![Application shows the selected document and its Ready status](/aws-internship-worklog/images/policy-assistant/ss1-browser/selected-source.png)](/aws-internship-worklog/images/policy-assistant/ss1-browser/selected-source.png)

*This SS1 capture shows one PDF selected in Selected PDFs only mode for the accepted AI case.*

[Open the mobile conversation history capture](/aws-internship-worklog/images/policy-assistant/ss1-browser/mobile-history.png). It shows the history view in the SS1 test session. The access control case has a separate acceptance record.

[Next · Rate a saved answer]({{< relref "/5-Workshop/5.5-Exercises/Feedback" >}}) · [Monitoring and troubleshooting]({{< relref "/5-Workshop/5.6-Operations" >}})

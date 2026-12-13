---
title: "Week 22 Worklog"
menuTitle: "Week 22 Worklog"
date: 2026-11-29
weight: 22
chapter: false
pre: " <b> 1.22. </b> "
---

## Weekly objectives {#week-22-objectives}

- Check R3 staging status and verify that an answer on the public app opens the correct PDF page.

## Work during the week {#tasks-for-the-week}

| Day | **Activity** | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Wed | **R3 staging checks** <br> - Review the `UPDATE_COMPLETE` CloudFormation status in the R3 record. <br> - Record that `/health` returned `200` and `/me` returned `401` without sign-in. | [25/11/2026](#wednesday-25112026) | 25/11/2026 | [Weekly notes on R3 staging](#wednesday-25112026) |
| Fri | **PDF citation check** <br> - Compare the public app’s answer with the approved 11-page policy PDF. <br> - Verify that the citation points to page 2 of the document. | [27/11/2026](#friday-27112026) | 27/11/2026 | [Final workshop]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) |
| Sat | **Recheck the PDF citation** <br> - Reopen the saved answer, compare the highlighted sentence, and read the full source page. | [28/11/2026](#saturday-28112026) | 28/11/2026 | [PDF citation evidence](/aws-internship-worklog/evidence/fcaj-final-citation.json) |
| Sun | **Consolidate test records, the Workshop and the estimate** <br> - Review the November 28–29 record, which shows 490 Python and 123 frontend tests passed locally and SAM built all six functions. <br> - Review sign-in, uploads, citations, expired sessions, access denials and stalled processing, then note what still needs verification. <br> - Add the exercises and evidence to the bilingual Workshop and review request volume, OCR pages and token assumptions. | [29/11/2026](#sunday-29112026) | 29/11/2026 | [Final workshop]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}}) <br> [Cost estimate]({{< relref "/5-Workshop/5.7-PolicyAssistant/Cost" >}}) <br> [Submission package]({{< relref "/5-Workshop/5.7-PolicyAssistant/Submission" >}}) |

## Weekly results {#week-22-achievements}

- On the public release, opened page 2 of the 11-page PDF and compared the answer with the highlighted excerpt in context.
- Preserved the R3 staging checks, local tests and SAM build as separate records when adding evidence to the Workshop.

[Final Workshop and evidence]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

### Daily notes

#### Wednesday (25/11/2026)

- Review the recorded UPDATE_COMPLETE state for R3 staging in CloudFormation.
- Record API health and the account endpoint’s behavior without sign-in.

#### Friday (27/11/2026)

- Review a public-app answer for one approved 11-page policy PDF.
- Compare the citation with page 2 to verify the document and page.

#### Saturday (28/11/2026)

- On November 28, reopen the saved answer, view the highlighted sentence, and check its context against the full page.
#### Sunday (29/11/2026)

- The November 28–29 record shows 490 Python passes, 123 frontend passes, and a successful SAM build for six functions. I added the steps and evidence to the bilingual Workshop.
- Review sign-in, PDF uploads, and citations. Note verified results and outstanding checks.
- Compare sample extraction cases with expired sessions, access issues, and stalled processing.
- Review workload, OCR pages, and token assumptions, then link evidence in the handover notes.

### Practice notes

#### Check a citation against the PDF

Open the cited document and page, then read the highlighted sentence with the surrounding text. The recorded public case pointed to **page 2 of an 11-page PDF**. The R3 staging record shows a separate API check. [Workshop and citation evidence]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

#### Use a citation control case {#use-a-citation-control-case}

Two documents can both have a page 2. I would treat opening the wrong document as a failure even if the page number matches. For the demonstration I want the document name, page and excerpt visible together so the audience can check the answer against the source.

{{< worklog-navigation >}}

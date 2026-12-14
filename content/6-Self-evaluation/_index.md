---
title: "Self-assessment"
date: 2024-01-01
lastmod: 2026-12-13
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

I applied what I learned during my **First Cloud AI Journey (FCAJ)** internship, from **July 1 to December 31, 2026**, to **PolicyOS AI**, a policy lookup application for an accessories shop. I developed it as an individual project, from proposing the architecture through development, testing and writing the bilingual lab guide. [Project proposal]({{< relref "/2-Proposal" >}}) · [PolicyOS AI Workshop]({{< relref "/5-Workshop/5.7-PolicyAssistant/FinalWorkshop" >}})

For document processing, I used Cognito for sign-in, S3 for PDF storage and SQS to pass jobs to a Lambda worker. When testing an upload, I checked the file version the system accepted, whether processing had finished and whether the user could reopen the cited page. This helped me learn how to test a feature across both the interface and the services behind it.

One of my clearest lessons came from a deadline question. The PDF did not contain the clause the expected answer assumed, so I recorded the insufficient-evidence response as appropriate. I then used a separate case with a **30-day clause on page 1** to verify the answer and citation. In the handover, I recorded **63 of 63 requirements passed in the SS1 acceptance environment** and **60 of 63 met in the strict comparison for public R7-RC2**. [Results and evidence]({{< relref "/5-Workshop/5.8-Evidence" >}})

I assessed myself against the following 12 criteria based on the work I completed. I rated myself **Fairly good** in two areas: recording results promptly and presenting concisely. In the [demo script]({{< relref "/5-Workshop/5.7-PolicyAssistant/Demo" >}}), I prepare the documents and mark where to pause so the audience can read each clause.

<div role="region" tabindex="0" aria-label="Self-assessment table, horizontally scrollable" style="overflow-x: auto;">
<div style="min-width: 36rem;">

| No. | Criterion | Reflection | Good | Fair | Average |
| --- | --- | --- | :---: | :---: | :---: |
| 1 | **Technical knowledge** | Applied Cognito, S3, SQS and Lambda to sign-in and PDF processing. I still need practice monitoring the system when several jobs enter the queue together. | ✅ | ☐ | ☐ |
| 2 | **Independent learning and research** | Studied when a PDF needs Textract and compared the recognized text with the original scan page by page. | ✅ | ☐ | ☐ |
| 3 | **Initiative** | Added an overnight delivery fee question to check how the app responds when the warranty PDF lacks the relevant clause. | ✅ | ☐ | ☐ |
| 4 | **Responsibility** | Followed the project through handover and documented what was verified and what remained limited in each deployment. | ✅ | ☐ | ☐ |
| 5 | **Discipline and compliance** | Kept a weekly worklog and recorded the environment in my evidence. I need to record timing and results as soon as each test ends. | ☐ | ✅ | ☐ |
| 6 | **Willingness to improve** | Reviewed the instructions and added screenshots for steps that were hard to picture, including support-request consent and the customer view of a published policy. | ✅ | ☐ | ☐ |
| 7 | **Communication** | Wrote instructions others can follow to repeat the PDF lab. In a demo, I need to be more concise and introduce the user scenario earlier. | ☐ | ✅ | ☐ |
| 8 | **Teamwork** | Checked the Prove It evidence with HCM15 Tyrex. I learned to agree earlier on who checks each point so the group has time to review its conclusion. | ✅ | ☐ | ☐ |
| 9 | **Attitude and professionalism** | Used sample data in tests, kept access to documents restricted and redacted sensitive information in report screenshots. | ✅ | ☐ | ☐ |
| 10 | **Problem-solving** | When a case failed, I reviewed the source and checked the extracted text, answer and cited page one step at a time. | ✅ | ☐ | ☐ |
| 11 | **Workshop contribution** | Completed the sample PDF, exercises, screenshots, demo video and cleanup steps for the Vietnamese and English versions. | ✅ | ☐ | ☐ |
| 12 | **Overall assessment** | Applied my AWS knowledge to an individual project with a repeatable lab. I want to get better at monitoring the application and presenting its results. | ✅ | ☐ | ☐ |

</div>
</div>

## Areas for improvement

- **Record test results immediately.** Keep the filename, version, time and outcome in one worklog entry so I can compare runs later.
- **Diagnose slow background jobs.** Practice comparing SQS message age, Lambda errors and logs for the same job to see whether it is waiting or the Worker encountered an error.
- **Set expected answers from the source.** Mark the relevant page and clause before running a test. Give more attention to negation, business-day units and policies that specify different terms.
- **Keep demos concise.** Start with one customer action, show the observed result and explain the part of the architecture that produced it.

[Worklog]({{< relref "/1-Worklog" >}}) · [Sharing and feedback]({{< relref "/7-Feedback" >}})

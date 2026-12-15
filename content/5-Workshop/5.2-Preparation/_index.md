---
title: "Prepare the environment"
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

## Choose how to follow the workshop

1. **Run the browser lab.** Use a browser, an approved test account and the [sample warranty PDF](/aws-internship-worklog/workshop/policyos-warranty-sample.pdf). Open the environment approved for the session. Enable **Extract sources without AI** in the core lab.
2. **Present from recorded evidence.** Open the [demo script]({{< relref "/5-Workshop/5.7-PolicyAssistant/Demo" >}}), the sample PDF and the [Console captures]({{< relref "/5-Workshop/5.3-Architecture#console-captures-for-reference" >}}). Use this path when a test account is unavailable.
3. **Reproduce from source.** Prepare Git, Python 3.12, Node.js 22, AWS SAM CLI and a separate source checkout. Target account, Region and permissions need their own approval for AWS deployment. [Windows reproduction guide](https://github.com/HuynhHao080/aws-policy-assistant/blob/70bf828be6bf6a9e0a0f699fccbc266fac8c7406/docs/reproducibility/README.md)

The browser exercise uses an approved test account. If you deploy on AWS, also prepare the AWS CLI and the lab account profile in **Singapore (ap-southeast-1)**. The deployment operator needs permission to prepare a Change Set, pass the CloudFormation execution role and clean up lab resources. [Open the deployment walkthrough]({{< relref "/5-Workshop/5.4-Deployment" >}}).

## Check the inputs

- Open the sample locally and find **“Warranty returns are accepted within 30 days.”** The PDF has one page and a text layer that can be inspected without OCR.
- Check the environment URL and approved account. An isolation exercise requires two separate test accounts. The core lab uses one.
- Prepare to record the PDF name, answer mode, source page and observed result. Use synthetic data in screenshots.

To verify the downloaded file, open PowerShell in the folder that contains it and run `Get-FileHash -LiteralPath .\policyos-warranty-sample.pdf -Algorithm SHA256`. The Workshop file has SHA-256 `8126defb692df99a6f293ba7226e36261eace6abfad026ee724ba67aceadc921`. If the filename or checksum differs, download it again from the link above before checking the clause.

## Readiness checklist for the core lab

| Check | Ready when |
| --- | --- |
| Environment and account | Signing in returns you to the approved lab app, and **My documents** opens under the test account. |
| Sample PDF | You can open it locally and select the line containing **30 days**. That is the text to compare after processing. |
| Exercise scope | One PDF, one supported question and one question outside its scope. Keep the same document for both. |
| Evidence | Prepare to note the time, answer mode, filename, page and excerpt. If you hit an error, record the symptom before trying again. |

If you are following the captures, use the recorded evidence in 5.8. Images labeled **policy-standard** or **filing-window-clarified** show separate acceptance fixtures. To reproduce the core lab, use **policyos-warranty-sample.pdf**.

[Next · Architecture and data flow]({{< relref "/5-Workshop/5.3-Architecture" >}}) · [Start Lab 1]({{< relref "/5-Workshop/5.5-Exercises/UploadPdf" >}})

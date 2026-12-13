---
title: "Upload a PDF and read its text"
weight: 1
chapter: false
pre: " <b> 5.5.1. </b> "
---

## Steps

1. Sign in with the approved test account. Open **My documents** (**Tài liệu của tôi**).
2. Select [`policyos-warranty-sample.pdf`](/aws-internship-worklog/workshop/policyos-warranty-sample.pdf) and choose **Upload and process** (**Tải lên và xử lý**). If the document is waiting for submission, use **Submit for processing** (**Gửi xử lý**) on its row.
3. Once the status changes to **Ready** (**Sẵn sàng**), open **View text** (**Xem văn bản**). Find “Warranty returns are accepted within 30 days” on page 1.

**Record** the filename, status, page count and passage visible in the app. If processing remains pending, use [the troubleshooting table]({{< relref "/5-Workshop/5.6-Operations" >}}) before uploading again.

## If the document is still pending

| Status in the Vietnamese UI | What to check next |
| --- | --- |
| **Chờ gửi xử lý** · Awaiting submission | Check the row for the file you just uploaded. If the upload succeeded and **Gửi xử lý** is available, submit for processing from that same row. |
| **Đang chờ** or **Đang đọc PDF** · Queued or reading | Use **Làm mới** to check the same row again. Leave the pending job in place. If it stays pending, record the time for the section 5.6 checks. |
| **Đang nhận dạng chữ (OCR)** · Recognizing text | Record the status. In the core lab, check the filename and text layer. For an approved scanned exercise, use the [page-by-page OCR checkpoints]({{< relref "/5-Workshop/5.5-Exercises/Validation#ocr" >}}). |
| **Không xử lý được** · Processing failed | Record the message, time and filename. Review the file requirements in 5.2 and [troubleshooting]({{< relref "/5-Workshop/5.6-Operations" >}}) before starting a different upload. |

## Check before going to Lab 2

| Check | Expected in the interface |
| --- | --- |
| Library | The sample filename appears with **Ready**. |
| Text viewer | It shows **page 1 of 1** and “Warranty returns are accepted within 30 days.” |
| Processing takes longer than expected | Record the status and time. Use [troubleshooting]({{< relref "/5-Workshop/5.6-Operations" >}}) to decide whether to check submission or background processing first. |

[![The sample warranty PDF is ready and page 1 text opens](/aws-internship-worklog/images/policy-assistant/workshop-local/01-sample-pdf-ready.png)](/aws-internship-worklog/images/policy-assistant/workshop-local/01-sample-pdf-ready.png)

*The local app uses simulated sign-in and processing services. Page 1 of 1 in the exact sample PDF shows the 30-day clause.*

[See the SS1 acceptance capture with a different test PDF](/aws-internship-worklog/images/policy-assistant/ss1-browser/extracted-document.png).

[Next · Ask and open the cited page]({{< relref "/5-Workshop/5.5-Exercises/Citations" >}})

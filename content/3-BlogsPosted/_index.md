---
title: "Technical Blogs"
lastmod: 2026-12-13
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

I wrote these three articles around questions that came up in **PolicyOS AI** and in **First Cloud AI Journey** sessions. Each article explains the problem, points to the original AWS material and relates it to the project.

## 3.1. [Lambda can run for 30 minutes. Should a PDF pipeline drop SQS?](3.1-blog1/)

A longer timeout gives the Worker more time. This article explains how SQS helps queue work, retry failures and trace a stalled PDF, using the PolicyOS AI Worker timeout case as an example.

## 3.2. [What changes when a Node.js web server runs directly on Lambda?](3.2-blog2/)

Starting with the AWS dashboard example, the article explains how Server-Sent Events deliver updates over one HTTP connection. It then proposes a comparison with polling for the PolicyOS AI PDF status page.

## 3.3. [The AI cited the right PDF page. Did it apply the right rule?](3.3-blog3/)

The article moves from opening a verified citation to checking an answer that overlooks an exception. It explains rule checks in Amazon Bedrock and connects the idea to an insufficient-evidence case in PolicyOS AI.

*All three articles are available on the Worklog. I will add links after publishing them in the AWS Study Group.*

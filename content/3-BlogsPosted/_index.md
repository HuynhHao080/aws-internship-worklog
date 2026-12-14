---
title: "Technical Blogs"
lastmod: 2026-12-14
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

These three articles grew out of questions I encountered while building **PolicyOS AI** and attending **First Cloud AI Journey** sessions.

## 3.1. [Lambda can run for 30 minutes. Should a PDF pipeline drop SQS?](3.1-blog1/)

What role does SQS still play when Lambda can run longer? A Worker timeout case from PolicyOS AI illustrates how SQS delivers the job again and when a message moves to the dead-letter queue.

Published December 13, 2026 · [Read the post in AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/posts/2369825047115787)

## 3.2. [What changes when a Node.js web server runs directly on Lambda?](3.2-blog2/)

Starting with an AWS dashboard example, the article explains how a Node.js server sends updates through Server-Sent Events (SSE). It then proposes a way to compare SSE and polling on the PolicyOS AI PDF status page.

Published December 14, 2026 · [Read the post in AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/posts/2370421620389463)

## 3.3. [The AI cited the right PDF page. Did it apply the right rule?](3.3-blog3/)

An answer can cite the right page and still miss a policy exception. The article uses that example to explain how rule checks in Amazon Bedrock work and when to abstain because the evidence is insufficient.

Published December 14, 2026 · [Read the post in AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/posts/2370440450387580)

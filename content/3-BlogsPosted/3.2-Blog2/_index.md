---
title: "What changes when a Node.js web server runs directly on Lambda?"
lastmod: 2026-12-14
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

Published December 14, 2026 · [Read the post in AWS Study Group VN](https://www.facebook.com/groups/awsstudygroupfcj/posts/2370421620389463)

At FCAJ Community Day, I attended a session on **AWS Lambda Web Functions**. I was familiar with Lambda invoking a handler in response to an event. The AWS Compute Blog example helped me picture how a Node.js web server can run on Lambda under a different model. [FCAJ Community Day report]({{< relref "/4-EventParticipated/4.5-Event5" >}})

## From an event handler to an HTTP server

With Lambda Web Functions, a Node.js application can listen for HTTP requests on a port. AWS demonstrates this with a dashboard using **Server-Sent Events (SSE)**. The browser opens a connection and the server sends periodic updates over it. This illustrates why a conventional HTTP server can be useful when an interface needs a continuous stream of updates. [AWS example](https://aws.amazon.com/blogs/compute/exploring-aws-lambda-web-functions-for-building-web-applications/)

## Following a connection through the SSE dashboard

The browser opens a stream and the Node.js server sends multiple events on the same HTTP response. If that connection drops, the interface needs to reconnect and recover the latest status. In the AWS example, the server reads its listening address from `AWS_LAMBDA_HTTP_ENDPOINT`. The original article links to the sample so readers can run the dashboard locally before trying it on AWS.

![SSE dashboard showing execution environment uptime and open connections](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2026/09/30/ComputeBlog-2664-2.png)

*Figure 2 from the AWS Compute Blog. The dashboard makes open SSE connections visible.*

## What does waiting cost?

The dashboard’s load button causes a short CPU spike, followed by a decline. AWS describes billing in terms of requests, memory, and active CPU. To compare polling and SSE for a PDF status page, I would measure requests, connection lifetimes, and traffic during reconnects. A single CPU chart cannot estimate the total bill.

![Dashboard chart showing a short spike in CPU usage](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2026/09/30/ComputeBlog-2664-3.png)

*Figure 3 from the AWS Compute Blog. The chart shows how active CPU changes during a connection.*

## Concurrency, regions, and authentication

One Web Functions environment can serve several concurrent requests. Lambda adds environments as traffic grows within configured limits. The AWS authors used a stream-heavy load test and CloudWatch to observe connections, environments, and CPU time. A client should handle HTTP 429 at endpoint limits and avoid synchronized reconnects.

![Multiple SSE connections held in one execution environment](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2026/09/30/ComputeBlog-2664-4.png)

*Figure 4 from the AWS Compute Blog. This is a result from the AWS sample.*

The multi-Region example uses latency-based routing. The figure below shows a request measured in the authors’ setup, so I would repeat the measurement from the expected user locations. The sample endpoint is public. A design for private documents also needs session authentication and a document permission check for each status stream.

![Dashboard served from a region closer to the caller](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2026/09/30/ComputeBlog-2664-6.png)

*Figure 6 from the AWS Compute Blog. The screenshot illustrates multi-Region routing in the sample.*

## How it relates to PolicyOS AI

The PolicyOS AI interface can check document status while a worker processes the PDF. If I tried sending those updates over SSE, I would compare how quickly each approach delivers new status, how it handles reconnection, and how it checks document access. The AWS dashboard gives me a reference for that comparison.

I would consider SSE for continuous updates. For a handful of discrete statuses such as processing, ready, and failed, periodic checks remain easy to explain and operate.

## An SSE prototype for the PDF status page

I would limit an SSE prototype to a single document status page. After upload, the browser fetches the current status through the API. If processing is still underway, it opens a stream for that document. The browser closes the stream when it receives **Ready** or **Failed**. The Q&A page keeps its current HTTP flow.

The gap between the initial status read and the stream opening is easy to miss. The worker might finish during that interval. The server could send the current status as soon as the stream opens and follow it with later changes. When a browser resumes from sleep or changes networks, it should refresh its status before opening a new stream. Each connection also needs a document access check against the current session.

| Test case | Expected behavior |
| --- | --- |
| The PDF finishes before the stream opens | The interface immediately receives the final status. |
| The network drops while the worker finishes | The interface recovers the current status after reconnecting. |
| Multiple tabs watch the same document | Tabs converge on the same status and close their streams when processing ends. |
| The session expires before reconnection | The interface asks the user to sign in before displaying the document status. |

## Comparing SSE and polling on the same job

For illustration, a page that polls every five seconds for one minute sends about twelve status requests during that interval. One healthy SSE connection can receive many changes, but it uses resources while waiting. Actual costs depend on open tabs, page exits, and reconnect frequency. The twelve requests are an illustration of load rather than a cost estimate.

I would run both interfaces against the same inputs and server-side status changes. I would measure the time from a status change to its appearance in the UI, request count, concurrent connections, and recovery after a network drop. Polling can be sufficient when users mainly need one final update. SSE becomes worth testing when the page needs to surface several processing stages promptly.

## From worker state to a browser update

I would keep the SSE payload to the document ID, state, state version, and update time. The API reads those fields from a record the caller is authorized to see. When the worker writes a new state, the stream sends the corresponding update. The interface applies updates to the open document and can ignore late or duplicate messages using the state version. PDF contents and excerpts still use the document access flow described in the workshop.

A hypothetical sequence shows why versioning helps. The browser opens the stream and receives **Processing**, version 4. Its connection drops just as the worker finishes. On reconnect, the server sends **Ready**, version 5. If an older status response arrives late, the interface can ignore version 4. For a page that needs only the final state, reading the latest record after a reconnect is straightforward to test. If users need a history of every transition, storing and replaying events becomes a separate requirement.

## Measuring from the user’s perspective

I would feed identical state changes to both interfaces. The test would include a stable network, a disconnect and reconnect, and several tabs watching the same document. I would also measure how long users actually keep the page open. A job that lasts five minutes has a different impact if the user closes the page after a few seconds.

| Question | How I would measure it |
| --- | --- |
| How much sooner does the user see a status update? | Measure the time from the record changing to the interface displaying it. |
| Does closing the tab end monitoring? | Check for remaining streams or requests after the tab closes. |
| Does the interface recover when the network changes? | Check the final state, reconnect attempts, and stale updates that make the display move backward. |
| Can users see progress for the correct documents? | Use two accounts with separate test documents and verify access through both the read endpoint and the SSE stream. |

I would decide based on the difference users can perceive and the effort required to operate it. Saving a brief wait may provide little value compared with maintaining connections and handling reconnects. If users routinely watch the status page and need several quick updates, the measurements may support using SSE on that page.

## What I took back to PolicyOS AI

The current document page polls an API for status. SSE is the alternative proposed in this article. I would run the same PDF job through both approaches and measure the delay from the Worker update to the visible status. I would also test reconnecting after a network interruption and requesting another account's private document status.

## References

- Julian Wood, Kim Wendt, Samrat Karak (October 13, 2026). [Exploring AWS Lambda Web Functions for building web applications](https://aws.amazon.com/blogs/compute/exploring-aws-lambda-web-functions-for-building-web-applications/).

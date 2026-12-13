---
title: "Week 10 Worklog"
menuTitle: "Week 10 Worklog"
date: 2026-09-06
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

## Weekly objectives {#week-10-objectives}

- Compare synchronous communication with asynchronous processing through a queue.
- Review how SNS and SQS distribute events and let consumers process messages independently.

## Work during the week {#tasks-for-the-week}

| Day | **Activity** | Start Date | Planned Completion | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **Tracing an asynchronous order workflow** <br> - Follow the The Cozy Brew architecture from the browser through `order-publisher` to the `CoffeeOrders` SNS topic. <br> - Identify the order submission flow and the work behind the queues. Compare when the app acknowledges submission with when a consumer finishes processing. <br> - Review why orders can still be submitted while the baristas have pending work. | [31/08/2026](#monday-31082026) | 31/08/2026 | [Architecture and event flow](https://000077.awsfcaj.com/1-introduce/1.1-architecture/) |
| Tue | **SQS message lifecycle** <br> - Trace a message from publication to receipt and deletion after successful processing. <br> - Walk through a consumer receiving an order without deleting it: the message is hidden for the **visibility timeout** and can then reappear. Compare that with the maximum **retention period**. <br> - Review how messages move from `BaristaQueue` to `BaristaDLQ` after exceeding the allowed receive count. | [01/09/2026](#tuesday-01092026) | 01/09/2026 | [Amazon SQS and dead-letter queues](https://000077.awsfcaj.com/1-introduce/1.3-sqs/) |
| Wed | **Choosing Standard or FIFO queues** <br> - Review the comparison of delivery order and duplicates for Standard and FIFO queues. <br> - Check how `MessageGroupId` maintains order within a group and how a deduplication ID handles a duplicate send. <br> - Explain why The Cozy Brew uses Standard for parallel preparation. Compare it with a reservation workflow that needs ordering within a group. | [02/09/2026](#wednesday-02092026) | 02/09/2026 | [SQS queue types](https://000077.awsfcaj.com/1-introduce/1.3-sqs/) |
| Thu | **Tracing SNS fan-out and filtering** <br> - Review the one-item test and identify the event destinations: confirmation email and `BaristaQueue`. <br> - Inspect the lab’s `VIPExpressQueue` subscription and see how the filter evaluates the `quantity` attribute against a threshold of five items. <br> - Compare standard and VIP orders to identify which subscription receives an additional copy when the filter matches. | [03/09/2026](#thursday-03092026) | 03/09/2026 | [Event distribution with fan-out](https://000077.awsfcaj.com/3-simplesubpub/3.2-order-fanout/) <br> [SNS message filtering](https://000077.awsfcaj.com/4-messagefiltering/4.1-filter-policy/) |
| Fri | **Verifying messages from SNS to SQS** <br> - Trace the order ID from the confirmation screen to the email and SQS branches of the fan-out lab. <br> - Review **Send and receive messages → Poll for messages** on `BaristaQueue`. Compare the order in **Body** with the `drink`, `size`, `quantity`, and `is_vip` attributes. <br> - Check the expected result for a standard order: `BaristaQueue` receives the message and `VIPExpressQueue` stays empty. | [04/09/2026](#friday-04092026) | 04/09/2026 | [Placing an order and verifying fan-out](https://000077.awsfcaj.com/3-simplesubpub/3.2-order-fanout/) <br> [Checking messages in SQS](https://000077.awsfcaj.com/3-simplesubpub/3.3-sqs-verify/) |
| Sat | **CloudThinker × FCAJ Prove It, Day 01: GOVERN · Observe Before You Act** <br> - Join team HCM15 (Tyrex) and examine how cloud security boundaries change when an AI agent is granted access. <br> - Define identity, least-privilege permissions, and operating boundaries before granting access. Use a read-only agent to review the AWS demo account and record evidence-based observations. <br> - Complete the team’s Agentic Cloud Review and practice the Agent Supervisor role. | [05/09/2026](#saturday-05092026) | 05/09/2026 | [Event report]({{< relref "/4-EventParticipated/4.1-Event1#day-01--govern--observe-before-you-act" >}}) <br> [Luma event listing](https://luma.com/jdp0atfd) |

## Weekly results {#week-10-achievements}

- Traced the order example from receipt through consumer processing and followed the path to the DLQ on failure.
- In the first Prove It session, HCM15 checked its observations against evidence from a demo account using read-only access.

[Background PDF processing in week 16]({{< relref "/1-Worklog/1.16-Week16" >}})

### Daily notes

#### Monday (31/08/2026)

- Trace an order from the application through Lambda to SNS.
- Distinguish when the order is acknowledged from when background processing finishes.

#### Tuesday (01/09/2026)

- Trace a message from arrival in SQS to receipt and deletion after processing.
- Distinguish visibility timeout, retention, and the conditions for moving messages to a dead-letter queue.

#### Wednesday (02/09/2026)

- Compare Standard and FIFO queues by ordering, duplicates, and parallel work.
- Explain the roles of message groups and deduplication IDs in a FIFO queue.

#### Thursday (03/09/2026)

- Compare destinations for standard and VIP orders in a fan-out design.
- Use the quantity attribute to explain why a subscription receives a copy when its filter matches.

#### Friday (04/09/2026)

- Compare the order ID shown in the app with the message in SQS.
- Distinguish the order body from metadata used to inspect or route the message.

#### Saturday (05/09/2026)

- Review the AWS demo account with HCM15 using read-only access and check observations against their sources.
- Complete the Agentic Cloud Review with a focus on least privilege and agent boundaries.

### Practice notes

#### Follow a message from its queue to the DLQ

The diagram assumes the source queue has a dead-letter queue configured. This same pattern informs the [PDF background processing design]({{< relref "/1-Worklog/1.16-Week16" >}}).

{{< mermaid >}}
graph TD
  A["Message enters SQS"] --> B["Consumer receives message"]
  B --> C{"Processing successful?"}
  C -->|Yes| D["Delete message"]
  C -->|No| E{"Redrive threshold reached?"}
  E -->|No| F["Message can be received again after the visibility timeout"]
  F --> B
  E -->|Yes| G["Move message to DLQ"]
{{< /mermaid >}}

#### Example failure after order receipt

Suppose the visibility timeout is 30 seconds. The consumer receives the order at second 0 and fails at second 8 without deleting the message. The message can be received again after the visibility timeout. If failures continue, the redrive policy determines when it moves to the DLQ. An order ID ties the interface, message and processing attempts together. [SQS visibility timeout guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)

{{< worklog-navigation >}}

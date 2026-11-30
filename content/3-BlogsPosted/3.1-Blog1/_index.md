---
title: "AWS Lambda + SQS: Only one message fails, why does the entire batch get retried?"
date: 2026-10-31
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---


Suppose AWS Lambda receives a batch of **10 messages** from Amazon SQS Standard to process orders:

- **9 messages** are processed successfully.
- **1 message** fails due to invalid data.

You might think Lambda only needs to retry the failed message. However, by default, **all 10 messages may be retried**, including the 9 that succeeded.

![AWS Lambda and Amazon SQS Illustration](/images/3-baiviet/bai1.jpg)

## 1. Why is that?

When connecting Amazon SQS with AWS Lambda, AWS uses **Event Source Mapping** to pull messages from the queue and forward them to Lambda in batches.

By default, the result is evaluated for the entire batch:

- If Lambda succeeds and completes normally, all messages in the batch are deleted from SQS.
- If the function encounters an unhandled error, the entire batch is considered a failure.
- After the **Visibility Timeout** expires, the messages in the failed batch may reappear to be processed again.

A message that continuously causes errors is often referred to as a **poison-pill message**.

The problem is that not only does the failed message get retried, but successfully processed messages may also run again, increasing unnecessary processing attempts and the risk of creating duplicate data.

## 2. How to mitigate this situation?

AWS provides **Partial Batch Response** via the `ReportBatchItemFailures` configuration, allowing Lambda to report specifically which messages failed processing.

Returning to the initial example:

- **M1–M9:** Processed successfully → deleted from the queue.
- **M10:** Processing failed → retained for retry.

Thus, instead of retrying the whole batch, only the reported failed message is kept to be processed again.

However, you must **enable `ReportBatchItemFailures` in Event Source Mapping** and ensure the handler returns the exact list of failed messages. If the handler still throws an unhandled exception, the entire batch may still be treated as a failure.

## 3. Is Partial Batch Response enough?

**Not completely.**

Amazon SQS Standard uses an **at-least-once delivery** mechanism, meaning a message can still be delivered to the processor multiple times.

Therefore, in addition to Partial Batch Response, applications should implement:

- **Idempotency:** Retrying the same request does not cause unintended business side effects.
- **Dead-Letter Queue (DLQ):** When configured, helps move messages that continuously fail to a separate queue for inspection and handling.

## Key Takeaways

**Partial Batch Response** helps reduce unnecessary retries, while **Idempotency** helps protect data integrity when messages are retried. The two mechanisms complement each other, rather than replace one another.

### Original Post

[Read post on Facebook](https://www.facebook.com/share/p/1C8K1bvGzK/)

### References (AWS Official Documentation)

1. [Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
2. [Handling errors for an SQS event source in Lambda](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html)
3. [Benefits of using partial batch responses for Amazon SQS](https://docs.aws.amazon.com/prescriptive-guidance/latest/lambda-event-filtering-partial-batch-responses-for-sqs/benefits-partial-batch-responses.html)
---
title: "Published Blog Posts"
date: 2026-11-27
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

{{% notice warning %}}
⚠️ **Note:** The information below is for reference only; please **do not copy verbatim** for your report, including this warning.
{{% /notice %}}

Here is the list and introduction of the blog posts published on [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj):

###  [Blog 1 - AWS Lambda + SQS: Only one message fails, why does the entire batch get retried?](3.1-Blog1/)
This blog explains the default Event Source Mapping behavior when connecting Amazon SQS Standard with AWS Lambda, analyzing why a single failed message (poison-pill message) can cause an entire batch of 10 messages to be retried. The post provides detailed guidance on implementing Partial Batch Response (`ReportBatchItemFailures`) combined with Idempotency and Dead-Letter Queues (DLQ) to reduce unnecessary retries and safeguard data integrity.

###  [Blog 2 - AWS S3: Lifecycle configured to delete data, why can storage fees still be charged?](3.2-Blog2/)
This blog analyzes the interaction between S3 Versioning and Lifecycle Expiration rules, explaining why the Object Count increases from 100 to 200 as S3 creates Delete Markers and moves older versions to Noncurrent Versions. The article outlines critical items to review, including timeline mechanics, key metrics in S3 Storage Lens, and rule filtering setups to avoid unexpected storage charges.

###  [Blog 3 - AWS API Gateway: How misconfigured Authorizer Caching allows regular users to access Admin APIs](3.3-Blog3/)
This blog analyzes the security risks associated with enabling Authorizer Caching for Lambda Authorizers (Simple Response) on API Gateway HTTP APIs. When the Identity Source depends only on the Authorization token without `$context.routeKey`, an Allow evaluation from a regular user route can be inappropriately reused for Admin routes. The post details 3 mitigation strategies: adding `$context.routeKey`, switching to IAM Policy responses, and enforcing backend authorization controls.
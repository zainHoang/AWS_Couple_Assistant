---
title: "Event 3"
date: 2026-11-14
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

**# Harvest Report “From Prototype to Production”**

**### Event Purpose**
- Explore the process of developing and operating AI applications from prototype to real-world production environments.
- Introduce AI architectures on AWS including Amazon Bedrock AgentCore, RAG (Retrieval-Augmented Generation), security, monitoring, and application operations.
- Provide guidance on designing AI systems that ensure security, scalability, reliability, and operating cost optimization.

**### Speaker List**
- Solutions Architects and AI/Cloud Specialists from AWS.

**### Highlighted Content**

**#### 1. Transitioning from Prototype to Production Systems**
- **Security**: Manage access permissions and protect application data using AWS IAM and AWS KMS.
- **Scalability**: Utilize Load Balancing and Auto Scaling to dynamically adapt to traffic changes.
- **Reliability**: Combine health checks, error handling, and recovery mechanisms to reduce service interruptions.
- **Cost Optimization**: Select appropriate infrastructure and AI model sizes rather than always using the largest model.

**#### 2. Exploring Amazon Bedrock AgentCore**
- **Runtime**: Provides the environment for executing and managing the AI Agent lifecycle.
- **Gateway**: Helps agents securely connect to external tools and APIs.
- **Memory**: Maintains context and retains information across multiple user interaction turns.
- **System Integration**: Connect existing internal systems with AI components hosted on AWS without moving the entire system to the cloud.

**#### 3. RAG and Document Retrieval (Retrieval-Augmented Generation)**
- **Document Preparation & Indexing**: Split documents into smaller sections and use embedding models to convert content into vectors for semantic search.
- **Retrieval & Answer Generation**: Search relevant document sections to provide context for the model to generate answers.
- **Evaluating RAG Systems**: Providing reference documents does not automatically guarantee accurate answers; both retrieval quality and response accuracy must be evaluated independently.

**#### 4. Controlling AI Agent Actions**
- **Multi-Agent Routing**: Organize specialized agents (information retrieval, document research, drafting) using routing mechanisms via FastAPI & Strands.
- **Human-in-the-Loop Mechanism**: For critical actions (e.g., ticket processing), agents generate drafts but require human approval before submission.
- **Least Privilege Access**: Restrict agent permissions to only the tools and resources required for their assigned tasks.

**#### 5. Monitoring and Operating AI Applications on AWS**
- **Infrastructure Architecture**: Use Amazon ECR (container image storage), Amazon ECS with AWS Fargate (application execution), ALB (traffic distribution), Secrets Manager, and AWS Budgets.
- **System Observability with Langfuse**: Perform detailed tracing across execution steps (retrieval, model calls, tool calls) to quickly pinpoint root causes of errors or latency.

**### Key Learnings**

**#### Design Mindset**
- **Production-First Mindset**: Design AI applications for long-term operation from the start rather than stopping at a prototype demo.
- **Shift-Left Security & Cost**: Consider security, scalability, and budget early during the architecture design phase.
- **Human Oversight**: Maintain human approval over critical AI actions that modify data or impact users.

**#### Technical Architecture**
- **Comprehensive AI Agent System**: A complete AI system requires coordination between Runtime, Gateway, Memory, and access control mechanisms.
- **Two-Dimensional RAG Evaluation**: Measure both the effectiveness of document retrieval and the quality of model answer synthesis.
- **Distributed Tracing**: Use observability tools like Langfuse to understand execution flows and optimize AI performance.

**### Application to Work (LoveSpot Project)**
- **Ensure Data Accuracy**: Validate venue data before presenting location recommendations to users.
- **AI Error Handling**: Build fallback mechanisms when external AI services fail to prevent cascading system outages.
- **Performance Monitoring**: Track request processing times to improve user experience during search and itinerary creation.
- **Security & Cost Management**: Safely load configuration secrets and effectively manage AWS infrastructure costs.

**### Experience During the Event**
Attending the **“From Prototype to Production”** session provided me with a realistic and comprehensive perspective on bringing an AI application from a prototype to production. Key takeaways include:

**#### Learning from Industry Experts**
- Gained standard industry insights on designing secure, reliable, and cost-efficient AI architectures on AWS.
- Understood why a feature that runs well in a test environment still requires significant infrastructure handling before serving real users.

**#### Hands-On Technical Insights**
- Deepened understanding of Amazon Bedrock AgentCore components (Runtime, Gateway, Memory).
- Mastered the two-stage RAG workflow and evaluation methods from retrieval to generation.
- Explored multi-agent orchestration paired with Human-in-the-Loop approval workflows.

**#### Leveraging Modern Tools**
- Learned about **Langfuse** for AI Agent observability through distributed execution tracing.
- Understood containerized deployment patterns using Amazon ECR, ECS Fargate, ALB, and configuration management via Secrets Manager.

**#### Key Lessons Learned**
- Making an AI feature work is only the beginning; maintaining reliability, security, and operational control is the key to production success.

**#### Event Photos**
* Insert your photos here

> Overall, the event provided clear technical directions that boosted my confidence in continuing my AWS studies and designing reliable AI applications.

![Photo 1](14.11.1.jpg)
![Photo 2](14.11.2.jpg)
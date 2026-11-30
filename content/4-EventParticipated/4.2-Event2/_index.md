---
title: "Event 2 - FCAJ Mini Meeting"
date: 2026-10-24
weight: 2
chapter: false
pre: " <b> 4.3. </b> "
---

### Event Introduction
On **October 24, 2026**, I attended the **FCAJ Mini Meeting**, a technical sharing session within the First Cloud AI Journey community.

The event introduced several topics related to artificial intelligence and cloud computing, including **Vietnamese Voice AI**, **AWS Resource Access Manager (RAM)**, **AWS Security Agent**, and **Amazon Bedrock AgentCore**.

Through the presentations, I had the opportunity to learn how these technologies are applied in real-world systems. This harvest report synthesizes notes and presentation materials from the event.

### Event Information
- **Event Name:** FCAJ Mini Meeting.
- **Date:** October 24, 2026.
- **Role:** Participant.
- **Main Topics:** Voice AI, AWS RAM, AWS Security Agent, and Amazon Bedrock AgentCore.

### 1. Hear, Think, Speak — Building Vietnamese Voice AI
Speaker **Kiet Tran**, AI Engineer at Revve AI, presented the topic **Hear, Think, Speak: Building a Vietnamese Voice-AI Contact Center on AWS**.

The session introduced how to build AI systems capable of voice communication, particularly in scenarios such as customer service contact centers and interviews.

One key point I noted was that a Voice AI system must not only generate accurate answers but also detect when the user finishes speaking, process the content, and respond quickly enough to maintain natural conversation flow.

#### Three Approaches to Building Voice Agents
The speaker introduced three approaches:
- **Cascade:** Splits processing into steps: ASR → LLM → TTS. The system converts speech to text, processes content using a language model, and generates voice responses.
- **Speech-to-Speech (S2S):** Uses models that handle audio for both input and output.
- **Full Duplex S2S:** Aims for simultaneous listening and speaking capabilities, bringing interactions closer to natural conversation.

According to the presentation, the development team currently uses **Cascade in production environments** while continuing to experiment with Speech-to-Speech methods.

For Vietnamese language processing, the Cascade approach allows the team to select suitable individual components and control content via the intermediate text processing stage.

Through this, I understood that choosing a Voice AI architecture should be based on practical requirements regarding voice quality, latency, logging capabilities, and the flexibility to replace or improve individual components.

#### Call Processing Flow and AWS Architecture
In the architecture slide, the system involved multiple coordinating components:
- SIP Server and Media Server.
- Noise Cancellation.
- Turn Detection.
- Speech-to-Text.
- LLM combined with Flow Engine.
- Text-to-Speech.

The presentation also showcased Revve's deployment architecture within an AWS Region and within a client's AWS account.

Additionally, the speaker shared a POC designed for a bank in Vietnam, covering steps from request intake, information verification, call intent determination, to processing via API or forwarding to human agents.

This example helped me understand that a real-world Voice AI application involves much more than speech recognition and generation models—it must integrate deeply with business processes.

### 2. AWS Resource Access Manager — Sharing Resources Across Accounts
Speaker **Long Huynh** introduced **AWS Resource Access Manager (AWS RAM)**.

The topic opened with challenges faced when an organization operates multiple AWS accounts and needs to share resources across them.

Key topics included:
- **Multi-account Challenge:** Difficulties in managing infrastructure across multiple AWS accounts.
- **AWS RAM:** A service supporting the sharing of supported AWS resource types.
- **Resource Share:** Defining resources, share principals, and access permissions.
- **Sharing Workflow:** The process of sharing resources from owning accounts to consuming accounts.
- **Regions and Availability Zone IDs:** Considerations regarding resource scope and deployment zones.
- **RAM in Landing Zone:** The role of resource sharing in enterprise environments.

According to my notes, the speaker also mentioned that AWS RAM supports sharing resources across over 40 AWS services.

My main takeaway is that when managing multi-account environments, one must clearly define **which resources to share, to which accounts, and with what access permissions**.

This presentation gave me valuable insights into organizing AWS infrastructure at a multi-account scale, rather than working only with isolated services in a single account.

### 3. AWS Security Agent — Securing Web Applications
Speaker **Thinh** shared the topic **Securing Your Web Apps With AWS Security Agent**.

The content introduced approaches using AI Agents to support security evaluation activities for web applications.

One area I paid close attention to was **Design Security Review**.

According to the presentation slides, the tool can utilize documents such as:
- Markdown-formatted design documents.
- Infrastructure-as-Code Terraform configurations.
- Pre-configured security requirement rule sets.

This input data is used to support design reviews against corresponding security standards.

Through this section, I recognized that security verification does not have to wait until application development is complete. Security risks can be evaluated right from the system design phase.

The speaker also addressed cost considerations in **The Pricing Reality**.

I learned that when utilizing AI Agent tools, one must evaluate the scope of work and execution runtime to assess cost efficiency properly.

### 4. Amazon Bedrock AgentCore — Runtime and Memory Architecture
Speaker **Xuan An** presented on **Amazon Bedrock AgentCore**, focusing on two main components: **Runtime** and **Memory Architecture**.

The first part introduced concepts surrounding AI Agents, Agentic AI, and Agentic Systems before diving deeper into AgentCore components.

#### AgentCore Runtime
The Runtime section provided an overview of the execution environment designed for AI Agent applications.

Through this, I recognized that an AI Agent system requires runtime execution and management mechanisms, rather than simply invoking an AI model to receive outputs.

#### AgentCore Memory
In the Memory section, the speaker explained how interaction information is organized as events and related data fields.

Key concepts included:
- **Memory ID:** Identifier for the Memory context.
- **Actor ID:** Identifier for the participating actor in the interaction.
- **Session ID:** Identifier for the interaction session.
- **Payload:** The recorded data content.
- **Timestamp:** The exact time of event occurrence.
- **Branch:** Information related to interaction branches or threads.

Through the slides, I gained a clearer picture of how session data can be structured and managed to support AI Agent operations.

Additionally, the presentation mentioned **Kiro Crew** and **App & Extensibility**—topics I look forward to exploring further when time permits.

### 5. Key Learnings
After the FCAJ Mini Meeting, I summarized several key takeaways:
- Understood fundamental differences between Cascade, Speech-to-Speech, and Full Duplex Speech-to-Speech.
- Learned how a Voice AI system combines audio processing, AI models, APIs, and business workflows.
- Understood the role of AWS RAM in sharing resources across multiple AWS accounts.
- Recognized the importance of conducting security evaluations early during system design.
- Developed awareness of cost factors when using AI tools for security reviews.
- Became familiar with Amazon Bedrock AgentCore Runtime and Memory concepts.
- Learned how context and interaction data are structured in AI Agent systems.

### 6. Connection to Personal Project
The project I am currently developing is a **restaurant recommendation and itinerary builder application in Ho Chi Minh City**.

At the time of attending the event, the project was in its initial phase, building basic UI and Backend framework components.

The concepts introduced provided valuable references for my project development process.

In particular, I realized that defining clear component responsibilities, managing data, and controlling request processing flows are essential when building AI applications.

Security insights also encouraged me to pay greater attention to reviewing system designs prior to deployment.

However, the technologies introduced during the event served as reference knowledge and **do not imply they have been implemented or deployed in my project**.

### 7. Personal Reflections
What interested me most in the Mini Meeting was how speakers presented the practical engineering challenges behind AI applications.

Previously, when exploring AI, I often focused heavily on models. However, through real-world examples of Voice AI and AI Agents, I saw that a production system requires many other components to operate effectively.

Topics such as AWS RAM and AgentCore Memory are still relatively new to me. Therefore, I need to continue reading documentation to master their usage.

Overall, the event expanded my knowledge of AI and AWS while giving me clearer directions for future learning and project development.

### 8. Event Photos
Below is reference photo documentation saved from the FCAJ Mini Meeting session.

#### Photo 1
![Photo 1 at FCAJ Mini Meeting](24.10.jpg)

### Summary
The **FCAJ Mini Meeting on October 24, 2026** gave me access to valuable topics covering Voice AI, AWS resource management, application security, and AI Agent architecture.

I was particularly interested in how AI systems integrate multiple components such as data processing pipelines, models, APIs, Memory, and business workflows.

The shared knowledge helped me understand that developing an AI application goes far beyond the AI model—it requires careful attention to system design, data management, and operational readiness in production.
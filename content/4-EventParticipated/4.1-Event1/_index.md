---
title: "Event 1 - FCAJ Buildrathon Kickoff"
date: 2026-09-26
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

### Event Introduction
On **September 26, 2026**, I attended the **FCAJ Buildrathon Kickoff** event under the First Cloud AI Journey program, hosted at the AWS office in Ho Chi Minh City.

The event covered the following main content:
- Introduction to the First Cloud AI Journey (FCAJ) program.
- Kickoff of the Buildrathon activity.
- Introduction and networking with CMC Global.
- Sharing by Mr. Truong regarding a work-support chatbot project.
- Introduction to the architecture of Market Slack Bot.

Through these presentations, I gained deeper insights into the FCAJ program and how an AI application is constructed to solve real-world workplace challenges.

### 1. Introduction to First Cloud AI Journey
The first part of the event focused on providing an overview of the **First Cloud AI Journey (FCAJ)** program.

The presentation helped members better understand the program's objectives, participation methods, and upcoming planned activities.

Through this section, I gained a clearer roadmap for learning and project development during the Buildrathon.

### 2. Kickoff Buildrathon
Next was the official launch of the **Buildrathon**.

The organizers introduced the Buildrathon activities and how teams will participate in developing projects within the program framework.

This part helped me understand the direction of Buildrathon, especially applying acquired knowledge to build products that solve practical problems.

### 3. Introduction and Networking with CMC Global
Another highlight of the kickoff session was the presentation from **CMC Global**.

Company representatives shared information about their organization and engaged in networking activities with program members.

The event also included gift giveaways for participants, creating a friendly and lively atmosphere.

Through this section, I learned more about CMC Global and the connection activities between enterprises and the tech learning community.

### 4. Mr. Truong's Sharing on the Chatbot Project
One of the topics I was most interested in was Mr. Truong's presentation on a chatbot project built to support cross-team collaboration.

According to the scenario shared, the project involved two teams operating in different locations:
- **Business Analyst (BA):** Working overseas.
- **Engineer:** Working in Vietnam.

Due to geographical distance and differences in coordination styles, exchanging requirements, updating information, and resolving issues could encounter certain difficulties.

From that real-world need, the development team built a **Triage Bot** to assist in receiving, classifying, and processing communication between the parties.

What caught my attention was that the chatbot was built from a specific problem in the workflow, rather than just for experimenting with AI technology.

### 5. Triage Bot and Defining the Role of AI
The **Triage Bot** was introduced as an information processing tool during inter-team communication.

In the demo section, I saw how the development team defined the bot's behavior and scope through the `SOUL.md` file.

Some components mentioned in the file included:
- **Identity:** Defines the identity and role of the bot.
- **Expertise:** Describes the expertise the bot needs to possess.
- **Tone & Style:** Specifies the communication style and response tone.
- **Skills Used:** Identifies the skills or tools utilized.
- **Domain-specific Protocols:** Defines handling rules for specific domains.
- **Anti-patterns:** Behaviors or handling methods to avoid.
- **Out of Scope:** Tasks that fall outside its operational scope.

What I found interesting was that the bot was not designed to answer every single request.

Instead, the development team clearly defined what tasks the bot is responsible for, what work it is allowed to execute, and when it should refrain from giving responses.

Through this section, I understood that building a chatbot does not depend solely on the AI model. Defining **roles, scope, operational rules, and response behaviors** is equally crucial to ensure the system meets actual user needs.

### 6. Architecture of Market Slack Bot
During the presentation, I was introduced to the overall architecture of **Market Slack Bot**.

The main processing flow was illustrated as follows:
**Slack → Socket Mode → Response Gate → Claude Code**

Besides the main flow, the system also incorporates supporting components such as:
- `SOUL.md`
- Memory
- `bot-schedule`
- Internal API
- Cron and Database

#### Socket Mode
Socket Mode utilizes a WebSocket connection enabling the application to receive events and interact with Slack.

#### Response Gate
The Response Gate sits in front of the bot's processing pipeline.

As I understood from the presentation, this component controls when the bot needs to respond, rather than processing and answering every message appearing in the system.

#### SOUL.md
The `SOUL.md` file is used to define the bot's role, communication style, rules, and operational boundaries.

#### Memory
Memory supports retaining context across exchanges.

Thanks to this, the bot can reference information from previous messages within the same conversation thread, rather than treating each request as completely independent content.

#### Bot Schedule
The `bot-schedule` component supports scheduled tasks or pre-planned activities.

#### Internal API
The Internal API serves internal data exchange and task processing within the application.

#### Cron and Database
Cron and Database support storing information, managing necessary data, and executing scheduled tasks.

Through the architecture section, I realized that a chatbot operating in a real production environment requires multiple coordinating components, far beyond simply sending requests to an AI model and receiving outputs.

### 7. How to Choose Components When Designing Systems
In the presentation, one quote stood out to me:
> "Each piece answered a question I actually faced."

As I understand it, every system component should exist to solve a specific problem encountered by the development team.

For the Market Slack Bot architecture, components serve distinct roles:
- **Slack:** The interface where users communicate and send requests.
- **Socket Mode:** Facilitates connection with Slack.
- **Response Gate:** Controls when the bot needs to respond.
- **SOUL.md:** Defines operational roles and boundaries.
- **Memory:** Retains conversation context.
- **Internal API:** Supports internal task processing.
- **Cron and Database:** Serves data storage and scheduled execution.

The key lesson I learned is not to add technologies to a system just because they are popular. First, understand the problem, then select the appropriate components to solve it.

### 8. Perspective on a Real-World AI Application
The Triage Bot introduction gave me a broader perspective on how a real-world AI application is organized.

Previously, when thinking of chatbots, I often focused mainly on the AI model and the APIs used to send requests.

However, through the presentation, I recognized that actual production systems require many other factors, such as:
- Scope and responsibilities of the bot.
- Conversation context management.
- Memory for retaining information.
- APIs connecting components.
- Databases for storage.
- Scheduled task execution mechanisms.
- Response control rules.

These components help AI applications operate more effectively within user workflows.

### 9. Networking and Knowledge Sharing at the Event
Beyond the technical content, the kickoff event included networking and introduction activities within the First Cloud AI Journey community.

The sharing from CMC Global and practical examples of the chatbot project provided additional insights into the software development environment and how teams with different responsibilities collaborate to solve problems.

In particular, the scenario of a BA working overseas and an Engineer working in Vietnam highlighted the importance of clear communication during product development.

### 10. Key Learnings
After attending the event, I summarized several notable takeaways:
- Gained a clearer understanding of FCAJ goals and Buildrathon activities.
- Learned more about CMC Global and networking opportunities in the program.
- Obtained additional perspectives on cross-team collaboration during project development.
- Understood common communication challenges between BAs and Engineers working in different locations.
- Learned how Triage Bot is utilized to receive, classify, and process information.
- Understood the role of `SOUL.md` in defining chatbot behaviors.
- Recognized the importance of Memory and Context in conversation flows.
- Explored the basic architecture of a Slack-integrated bot.
- Realized that an AI application requires multiple supporting components alongside the AI model.

### 11. Key Takeaways
What stood out most to me after the kickoff session was the sharing on **Triage Bot and Market Slack Bot architecture**.

From a real operational challenge between BAs and Engineers, the team built a chatbot solution to support communication and information handling.

Through this, I realized that developing an AI application should begin by identifying practical problems, followed by selecting the right models and architectures.

I also understood that an AI system needs a combination of multiple components such as Model, Memory, API, Database, Context, and response control mechanisms.

These are valuable insights for me to reference as I continue studying and building AI applications in the future.

### 12. Event Photos
Below are reference photos related to the FCAJ Buildrathon Kickoff session.

![Photo 1](26.09.1.jpg)
![Photo 2](26.09.2.jpg)

### Summary
The **FCAJ Buildrathon Kickoff on September 26, 2026** gave me a clearer understanding of the First Cloud AI Journey program and the Buildrathon roadmap.

Among the topics presented, the introduction to **Triage Bot and Market Slack Bot architecture** left the strongest impression on me.

Through this example, I learned that an AI application requires not just an artificial intelligence model, but also supporting components and processing mechanisms tailored to real-world needs.

The knowledge from this sharing session serves as a foundation for me to continue exploring system design and AI application development in my studies.

---
title: "Week 3 Worklog"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---


### Goals for Week 3:

* Get familiar with Backend architecture and configuration of CoupleLife AI.
* Separate test environment, test database, and development data.
* Review SECRET_KEY, AI configuration, and connect with secret management knowledge on AWS.

### Tasks to be implemented this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Read Backend structure, configuration module, and application initialization flow.<br>- List environment variables and scope of impact. | 28/09/2026 | 28/09/2026 |  |
| 3 | - Attend AWS Cloud and AI Day Ha Noi event<br>- Research separating test database from development environment.<br>&emsp; + Check connection string and database initialization.<br>&emsp; + Identify the risk of tests accidentally writing to real data. | 29/09/2026 | 29/09/2026 |  |
| 4 | - Implement **Test Database Isolation**.<br>- Verify tests always use a separate database. | 30/09/2026 | 30/09/2026 |  |
| 5 | - Review **Production SECRET_KEY** and how to load secrets from environment.<br>- Study IAM, Secrets Manager, and least privilege. | 01/10/2026 | 01/10/2026 | <https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html> |
| 6 | - Finalize **AI Configuration** for each environment.<br>- Test cases with missing or incorrect configuration. | 02/10/2026 | 02/10/2026 |  |

### Results achieved in Week 3:

.

* Understand what AWS is and grasp basic service categories:
  * Basic understanding of EC2 mechanism
  * Networking
  * Database
  * ...

* Learn more topics to expand ideas for the project.
  * Understand main configuration components and Backend initialization flow.
  * Distinguish test database from development database and test data isolation capability.
  * Reviewed SECRET_KEY, AI configuration, and connection to Secrets Manager on AWS
* Use AWS CLI to perform basic operations such as:
  * Checking account information & configuration
  * Getting region list
  * Viewing EC2 services
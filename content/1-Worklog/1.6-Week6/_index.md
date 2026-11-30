---
title: "Week 6 Worklog"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---


### Goals for Week 6:

* Finalize distance, detour, and progress order along the route.
* Integrate ranking, candidate filtering, and result limiting.
* Connect Route POI Discovery with Backend API and test edge cases.
* Learn about logging and monitoring for application testing.

### Tasks to be implemented this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Research **Distance & Detour Calculation**.<br>- Check distance from route to POI and detour cost. | 19/10/2026 | 19/10/2026 |  |
| 3 | - Build **Route Progress Ranking** and **POI Ranking Integration**.<br>- Combine position, distance, and relevance. | 20/10/2026 | 20/10/2026 |  |
| 4 | - Finalize **Candidate Filtering**, **Candidate Limit**, and Route POI Discovery integration.<br>- Ensure a stable number of results. | 21/10/2026 | 21/10/2026 |  |
| 5 | - Write tests for short routes, long routes, routes without POIs, and POIs near multiple route segments.<br>- Review performance. | 22/10/2026 | 22/10/2026 |  |
| 6 | - Read CloudWatch documentation and monitor basic logging.<br>- Update API documentation, prepare for Frontend integration. | 23/10/2026 | 23/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> |

### Results achieved in Week 6:



* Understand what AWS is and grasp basic service categories:
  * Basic understanding of EC2 mechanism
  * Networking
  * Database
  * ...

* Learn more topics to expand ideas for the project.
  * Complete detour, distance, and POI progress calculation steps along the route.
  * Integrate ranking, candidate filtering, and returned POI count limit.
  * Test multiple route types, record edge cases, and know how to use logs to assist Backend testing.
* Use AWS CLI to perform basic operations such as:
  * Checking account information & configuration
  * Getting region list
  * Viewing EC2 services
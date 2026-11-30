---
title: "Week 9 Worklog"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---


### Goals for Week 9:

* Implement Google Places Identity Resolution.
* Build provider, matching engine, and Selected POI Resolution.
* Save identity, cache, and test integration according to data contract.

### Tasks to be implemented this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Build **Google Places Provider** according to data contract.<br>- Separate provider calls from domain logic for easier testing. | 09/11/2026 | 09/11/2026 | <https://developers.google.com/maps/documentation/places/web-service/overview> |
| 3 | - Implement **POI Matching Engine**.<br>&emsp; + Compare name, coordinates, address, and provider identifier.<br>&emsp; + Handle multiple candidates or no results. | 10/11/2026 | 10/11/2026 |  |
| 4 | - Handle **Selected POI Resolution**.<br>- Check data when OSM POI and Google Places differ. | 11/11/2026 | 11/11/2026 |  |
| 5 | - Build **POI Identity Persistence & Cache**.<br>- Determine cache key, expiration, and data to be stored. | 12/11/2026 | 12/11/2026 |  |
| 6 | - Perform **Google Places Integration QA** with POIs having duplicate names, different coordinates, and missing addresses.<br>- Review IAM role, secrets, and error logs. | 13/11/2026 | 13/11/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html> |

### Results achieved in Week 9:



* Understand what AWS is and grasp basic service categories:
  * Basic understanding of EC2 mechanism
  * Networking
  * Database
  * ...

* Learn more topics to expand ideas for the project.
  * Separate Google Places provider from internal POI logic and build multi-attribute matching.
  * Finalize selected POI resolution flow along with identity/cache saving steps.
  * Test inconsistent data and identify permission requirements for integration.
* Use AWS CLI to perform basic operations such as:
  * Checking account information & configuration
  * Getting region list
  * Viewing EC2 services
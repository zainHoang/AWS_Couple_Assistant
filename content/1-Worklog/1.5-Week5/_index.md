---
title: "Week 5 Worklog"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---


### Goals for Week 5:

* Build Route-Based POI Discovery foundation in Backend.
* Research route sampling, POI discovery, data normalization, and filtering.
* Handle POIs outside corridor and duplicate records.
* Learn about S3 and IAM permissions for static assets.

### Tasks to be implemented this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Analyze origin, destination, and polyline.<br>- Design sampling point extraction method along the route. | 12/10/2026 | 12/10/2026 |  |
| 3 | - Build **Route Sampling** and **POI Discovery Along Route**.<br>- Verify search radius at sampling points. | 13/10/2026 | 13/10/2026 |  |
| 4 | - Implement **POI Normalization**.<br>&emsp; + Standardize name, address, coordinates, and POI type.<br>&emsp; + Handle invalid data. | 14/10/2026 | 14/10/2026 |  |
| 5 | - Build **POI Filtering**, **Route Corridor Filtering**, and **Duplicate POI Handling**.<br>- Evaluate the impact of the corridor. | 15/10/2026 | 15/10/2026 |  |
| 6 | - Test multiple routes and POI counts.<br>- Research S3 bucket, object, and IAM permissions. | 16/10/2026 | 16/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html> |

### Results achieved in Week 5:



* Understand what AWS is and grasp basic service categories:
  * Basic understanding of EC2 mechanism
  * Networking
  * Database
  * ...

* Learn more topics to expand ideas for the project.
  * Build the process of route sampling and finding POIs along the route.
  * Standardize data before filtering, while handling POIs outside the corridor and duplicate records.
  * Understand how S3 and IAM can support asset storage during deployment.
* Use AWS CLI to perform basic operations such as:
  * Checking account information & configuration
  * Getting region list
  * Viewing EC2 services
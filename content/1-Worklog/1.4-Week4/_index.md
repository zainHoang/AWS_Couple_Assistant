---
title: "Week 4 Worklog"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---


### Goals for Week 4:

* Analyze POI data integrity and synchronization with Google Maps.
* Fix location data errors, update URL Builder, and test navigation.
* Learn about VPC, subnets, and security groups for Backend deployment.

### Tasks to be implemented this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Analyze POI schema, name, address, latitude/longitude.<br>- Record data missing coordinates or inconsistent data. | 05/10/2026 | 05/10/2026 |  |
| 3 | - Perform **POI & Google Maps Investigation**.<br>- Compare search URLs, directions URLs, and POI data. | 06/10/2026 | 06/10/2026 | <https://developers.google.com/maps/documentation/urls/get-started> |
| 4 | - Implement **Fix POI Data Integrity**.<br>&emsp; + Standardize locations.<br>&emsp; + Check coordinates and address before saving. | 07/10/2026 | 07/10/2026 |  |
| 5 | - Update **Google Maps Navigation Accuracy** and URL Builder.<br>- Synchronize destinations when opening Google Maps from POI. | 08/10/2026 | 08/10/2026 | <https://developers.google.com/maps/documentation/urls/get-started> |
| 6 | - Test valid POIs, missing data, and coordinate changes.<br>- Read VPC, subnet, and security group documentation. | 09/10/2026 | 09/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html> |

### Results achieved in Week 4:



* Understand what AWS is and grasp basic service categories:
  * Basic understanding of EC2 mechanism
  * Networking
  * Database
  * ...

* Learn more topics to expand ideas for the project.
  * Identify and resolve main issues regarding POI data integrity.
  * Update Google Maps links so destinations closely align with selected POIs.
  * Test basic navigation cases and grasp foundational knowledge of VPC.
* Use AWS CLI to perform basic operations such as:
  * Checking account information & configuration
  * Getting region list
  * Viewing EC2 services
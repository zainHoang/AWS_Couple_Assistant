---
title: "Week 10 Worklog"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---


### Goals for Week 10:

* Build Hybrid POI Intelligence architecture combining OSM and Google Places.
* Standardize category, enrichment, and POI quality evaluation.
* Integrate ranking by category, user intent, route, and handle data conflicts.

### Tasks to be implemented this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Research **Hybrid POI Intelligence Architecture**.<br>- Separate source data, identity, and ranking data. | 16/11/2026 | 16/11/2026 |  |
| 3 | - Implement **POI Category Canonicalization** and **OSM POI Normalization**.<br>- Map categories to shared canonical groups. | 17/11/2026 | 17/11/2026 |  |
| 4 | - Integrate **Google Places Identity Integration**, **POI Identity Matching**, and **Hybrid POI Data Enrichment**. | 18/11/2026 | 18/11/2026 |  |
| 5 | - Build **POI Quality Scoring**, **Category-based Ranking**, and **User Intent-based Ranking**.<br>- Combine quality scores with user needs. | 19/11/2026 | 19/11/2026 |  |
| 6 | - Add **Route-based Ranking**, **POI Recommendation Priority**, and **POI Deduplication & Conflict Resolution**.<br>- Check recommendation order. | 20/11/2026 | 20/11/2026 |  |

### Results achieved in Week 10:



* Understand what AWS is and grasp basic service categories:
  * Basic understanding of EC2 mechanism
  * Networking
  * Database
  * ...

* Learn more topics to expand ideas for the project.
  * Define the roles of OSM, Google Places, and the identity layer in Hybrid POI Intelligence.
  * Standardize categories and POI data before scoring.
  * Integrate quality criteria, category, user intent, and route into ranking.
  * Handle duplicate cases or data conflicts between sources.
* Use AWS CLI to perform basic operations such as:
  * Checking account information & configuration
  * Getting region list
  * Viewing EC2 services
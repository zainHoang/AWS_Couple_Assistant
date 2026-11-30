---
title: "Worklog"
date: 2026-09-17
weight: 1
chapter: false
pre: " <b> 1. </b> "
---


**In this section**, you will find the complete worklog overview covering the **11-week** internship program, detailing the key tasks and achievements implemented each week.

Typically and by standard, a worklog is executed over approximately 3 months (throughout the internship period) with weekly contents as follows:

**Week 1:** [Get acquainted with AWS, basic services, Console, CLI, and EC2](1.1-week1/)
* Meet FCAJ members and review unit rules, regulations, and internship policies.
* Learn AWS overview and fundamental service categories (Compute, Storage, Networking, Database).
* Practice creating an AWS Free Tier account, installing, and configuring the AWS CLI.
* Study EC2 basics (Instance Types, AMI, EBS, Elastic IP) and practice remote SSH connectivity.

**Week 2:** [Study S3 Buckets, discuss Project ideas, and deep dive into EC2 configuration](1.2-week2/)
* Research AWS S3 Buckets and Objects theoretical concepts.
* Discuss project topics and key architecture concepts with the team at the AWS company office.
* Utilize AWS Management Console & AWS CLI to interact with core AWS services.
* Deep dive into EC2 Instance specifications (Ubuntu Linux, 2 vCPU, 4 GB RAM, 30 GB storage, Public IP).

**Week 3:** [Analyze Backend architecture, Test Database Isolation, and Secret Management](1.3-week3/)
* Review Backend structure, configuration modules, and application initialization flows for CoupleLife AI.
* Attend AWS Cloud and AI Day Ha Noi & research test database environment isolation.
* Implement Test Database Isolation to ensure testing activities do not overwrite production data.
* Review Production SECRET_KEY, AI Configuration, and study IAM & AWS Secrets Manager integration.

**Week 4:** [Analyze POI Data Integrity, Google Maps standardization, and learn VPC](1.4-week4/)
* Analyze POI schema, identifying missing coordinate fields and data inconsistencies.
* Investigate Google Maps Navigation Accuracy, compare search/direction URLs, and update URL Builder.
* Implement Fix POI Data Integrity to standardize locations and validate coordinates before saving.
* Test POI navigation scenarios and read foundational documentation on VPC, Subnets, and Security Groups.

**Week 5:** [Build Route-Based POI Discovery algorithms and S3/IAM permissions](1.5-week5/)
* Design and implement Route Sampling techniques & POI Discovery along route corridors.
* Implement POI Normalization covering name, address, coordinates, and category types.
* Build Route Corridor Filtering and Duplicate POI Handling algorithms.
* Evaluate discovery performance across multiple routes and research static asset management using S3 & IAM.

**Week 6:** [Detour Calculation, POI Ranking integration, and CloudWatch Monitoring](1.6-week6/)
* Research and implement Distance & Detour Calculation logic along route segments.
* Build Route Progress Ranking and integrate multi-attribute POI Ranking algorithms.
* Finalize Candidate Filtering and limit the number of returned POI candidate results.
* Write edge-case tests (short/long routes, empty POI routes) and explore CloudWatch logging.

**Week 7:** [Develop Frontend Route Input, integrate Routing API, and Interactive Map](1.7-week7/)
* Design Route Location Input UI and manage state for origin, destination, and intermediate coordinates.
* Integrate Routing API, handling loading states, API errors, and polyline map rendering.
* Build Route Map Display and synchronize map viewports according to origin/destination points.
* Render POI search results, synchronize POI Markers with result Cards, and protect against stale requests.

**Week 8:** [Itinerary Management, Route Recalculation, and Google Places Identity Audit](1.8-week8/)
* Implement Add/Remove POI to Itinerary features while preserving original origin/destination points.
* Build Multi-Waypoint Route Recalculation mechanisms whenever itinerary stops change.
* Add Stale Request Protection and handle itinerary resets when origin/destination change.
* Audit Google Places API, data storage policies, and design POI Identity Data Contracts.

**Week 9:** [Implement Google Places Provider, POI Matching Engine, and Cache](1.9-week9/)
* Build Google Places Provider adhering to data contracts, decoupled from core domain logic.
* Implement POI Matching Engine comparing names, coordinates, addresses, and provider identifiers.
* Handle Selected POI Resolution to resolve data discrepancies between OpenStreetMap (OSM) and Google Places.
* Build POI Identity Persistence & Cache mechanisms and execute integration QA testing.

**Week 10:** [Design Hybrid POI Intelligence Architecture and Multi-Criteria Ranking](1.10-week10/)
* Design Hybrid POI Intelligence architecture separating source data (OSM + Google Places) and identity layer.
* Implement Category Canonicalization and POI Data Quality Scoring.
* Integrate multi-criteria ranking based on Category, User Intent, Route characteristics, and priority scores.
* Build POI Deduplication and resolve data conflicts across multiple data providers.

**Week 11:** [Finalize Itinerary Optimization, Two-Opt, and Conflict Validation](1.11-week11/)
* Build Itinerary Optimization foundation supporting manual ordering, Drag-and-Drop, and keyboard reordering.
* Implement intermediate stop optimization using Route Progress ordering and Two-Opt algorithms.
* Build Schedule Validation, Conflict Detection, and Conflict Resolution proposals (Accept/Reject).
* Synchronize Itinerary, Route, and Map state; add Stale Revision Protection and perform final stage review.
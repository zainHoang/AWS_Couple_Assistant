---
title: "Week 8 Worklog"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---


### Goals for Week 8:

* Finalize POI integration with itinerary and route recalculation.
* Handle stale requests when origin, destination, or stops change.
* Research Google Places Identity Resolution, policy, and data contract.

### Tasks to be implemented this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Implement **Add POI to Itinerary** and **Remove POI from Itinerary**.<br>- Preserve origin and destination when changing intermediate stops. | 02/11/2026 | 02/11/2026 |  |
| 3 | - Build **Route Stops Management** and **Multi-Waypoint Route Recalculation**.<br>- Synchronize stops, route response, and map. | 03/11/2026 | 03/11/2026 |  |
| 4 | - Handle **Reset Itinerary When Origin/Destination Changes**.<br>- Add **Stale Request Protection** for the latest request. | 04/11/2026 | 04/11/2026 |  |
| 5 | - Audit **Google Places Identity Resolution**.<br>- Research Places API, policy, quota, and permitted storage data. | 05/11/2026 | 05/11/2026 | <https://developers.google.com/maps/documentation/places/web-service/overview> |
| 6 | - Design **POI Identity Data Contract**.<br>- Define identity, provider reference, coordinates, and resolution status. | 06/11/2026 | 06/11/2026 | <https://developers.google.com/maps/documentation/places/web-service/policies> |

### Results achieved in Week 8:



* Understand what AWS is and grasp basic service categories:
  * Basic understanding of EC2 mechanism
  * Networking
  * Database
  * ...

* Learn more topics to expand ideas for the project.
  * Integrate adding and removing POIs and recalculating multi-waypoint routes.
  * Properly reset itinerary when origin/destination changes and protect UI from stale responses.
  * Complete initial audit of Google Places and outline POI identity data contract.
* Use AWS CLI to perform basic operations such as:
  * Checking account information & configuration
  * Getting region list
  * Viewing EC2 services
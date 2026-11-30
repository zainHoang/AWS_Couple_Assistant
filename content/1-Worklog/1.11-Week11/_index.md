---
title: "Week 11 Worklog"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---


### Goals for Week 11:

* Finalize Itinerary Optimization foundation based on route and POIs.
* Support manual ordering, drag-and-drop, and keyboard-based reordering.
* Optimize intermediate stops using route progress and Two-Opt.
* Validate schedule, conflicts, synchronize route/map, and review integration.

### Tasks to be implemented this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Build **Itinerary Optimization Foundation** and **Itinerary Stop Ordering**.<br>- Preserve origin, destination, and intermediate stop optimization scope. | 23/11/2026 | 23/11/2026 |  |
| 3 | - Complete **Manual Stop Ordering**, **Drag-and-Drop Stop Reordering**, and **Keyboard-based Stop Reordering**.<br>- Check state after each operation. | 24/11/2026 | 24/11/2026 |  |
| 4 | - Implement **Intermediate Stop Optimization**, **Route Progress Ordering**, and **Two-Opt Optimization**.<br>- Integrate **Multi-Waypoint Routing**. | 25/11/2026 | 25/11/2026 |  |
| 5 | - Build **Itinerary Schedule Validation**, **Itinerary Conflict Detection**, and **Conflict Resolution Proposals**.<br>- Integrate Accept/Reject proposals. | 26/11/2026 | 26/11/2026 |  |
| 6 | - Add **Stale Revision Protection**, **Route & Map Synchronization**, and **Itinerary UI Integration**.<br>- Test integration and summarize implemented items. | 27/11/2026 | 27/11/2026 |  |

### Results achieved in Week 11:



* Understand what AWS is and grasp basic service categories:
  * Basic understanding of EC2 mechanism
  * Networking
  * Database
  * ...

* Learn more topics to expand ideas for the project.
  * Complete itinerary ordering foundation and stop reordering operations.
  * Preserve origin/destination, test intermediate stop optimization using route progress and Two-Opt.
  * Integrate schedule validation, conflict detection, and resolution proposals that can be accepted or rejected.
  * Synchronize itinerary, route, and map; add protection for stale revisions/requests and perform end-of-stage review.
* Use AWS CLI to perform basic operations such as:
  * Checking account information & configuration
  * Getting region list
  * Viewing EC2 services
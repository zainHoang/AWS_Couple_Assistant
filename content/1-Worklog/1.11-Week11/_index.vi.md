---
title: "Worklog Tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---


### Mục tiêu tuần 11:

* Hoàn thiện nền tảng Itinerary Optimization dựa trên route và POI.
* Hỗ trợ sắp xếp thủ công, drag-and-drop và keyboard-based reordering.
* Tối ưu điểm dừng trung gian bằng route progress và Two-Opt.
* Kiểm tra lịch trình, xung đột, đồng bộ route/map và rà soát tích hợp.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Xây dựng **Itinerary Optimization Foundation** và **Itinerary Stop Ordering**.<br>- Bảo toàn origin, destination và phạm vi tối ưu điểm trung gian. | 23/11/2026 | 23/11/2026 |  |
| 3 | - Hoàn thiện **Manual Stop Ordering**, **Drag-and-Drop Stop Reordering** và **Keyboard-based Stop Reordering**.<br>- Kiểm tra state sau mỗi thao tác. | 24/11/2026 | 24/11/2026 |  |
| 4 | - Triển khai **Intermediate Stop Optimization**, **Route Progress Ordering** và **Two-Opt Optimization**.<br>- Tích hợp **Multi-Waypoint Routing**. | 25/11/2026 | 25/11/2026 |  |
| 5 | - Xây dựng **Itinerary Schedule Validation**, **Itinerary Conflict Detection** và **Conflict Resolution Proposals**.<br>- Tích hợp Accept/Reject proposal. | 26/11/2026 | 26/11/2026 |  |
| 6 | - Bổ sung **Stale Revision Protection**, **Route & Map Synchronization** và **Itinerary UI Integration**.<br>- Kiểm thử tích hợp và tổng hợp hạng mục đã triển khai. | 27/11/2026 | 27/11/2026 |  |

### Kết quả đạt được tuần 11:



* Hiểu AWS là gì và nắm được các nhóm dịch vụ cơ bản:
  * Hiểu cơ bản cơ chế của EC2
  * Networking
  * Database
  * ...

* Biết thêm nhiều topic khác để mở rộng idea cho project.
  * Hoàn thiện nền tảng sắp xếp itinerary và các thao tác thay đổi thứ tự điểm dừng.
  * Bảo toàn origin/destination, thử nghiệm tối ưu điểm trung gian bằng route progress và Two-Opt.
  * Tích hợp kiểm tra lịch trình, phát hiện xung đột và đề xuất xử lý có thể chấp nhận hoặc từ chối.
  * Đồng bộ itinerary, route và bản đồ; bổ sung bảo vệ revision/request cũ và rà soát cuối giai đoạn.
* Sử dụng AWS CLI để thực hiện các thao tác cơ bản như:
  * Kiểm tra thông tin tài khoản & cấu hình
  * Lấy danh sách region
  * Xem dịch vụ EC2


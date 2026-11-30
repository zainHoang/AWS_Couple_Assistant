---
title: "Worklog Tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---


### Mục tiêu tuần 8:

* Hoàn thiện tích hợp POI với itinerary và route recalculation.
* Xử lý stale request khi origin, destination hoặc stops thay đổi.
* Nghiên cứu Google Places Identity Resolution, policy và data contract.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Triển khai **Add POI to Itinerary** và **Remove POI from Itinerary**.<br>- Giữ nguyên origin và destination khi đổi điểm trung gian. | 02/11/2026 | 02/11/2026 |  |
| 3 | - Xây dựng **Route Stops Management** và **Multi-Waypoint Route Recalculation**.<br>- Đồng bộ stops, route response và bản đồ. | 03/11/2026 | 03/11/2026 |  |
| 4 | - Xử lý **Reset Itinerary When Origin/Destination Changes**.<br>- Bổ sung **Stale Request Protection** cho request mới nhất. | 04/11/2026 | 04/11/2026 |  |
| 5 | - Audit **Google Places Identity Resolution**.<br>- Nghiên cứu Places API, policy, quota và dữ liệu được phép lưu. | 05/11/2026 | 05/11/2026 | <https://developers.google.com/maps/documentation/places/web-service/overview> |
| 6 | - Thiết kế **POI Identity Data Contract**.<br>- Xác định identity, provider reference, tọa độ và trạng thái resolution. | 06/11/2026 | 06/11/2026 | <https://developers.google.com/maps/documentation/places/web-service/policies> |

### Kết quả đạt được tuần 8:



* Hiểu AWS là gì và nắm được các nhóm dịch vụ cơ bản:
  * Hiểu cơ bản cơ chế của EC2
  * Networking
  * Database
  * ...

* Biết thêm nhiều topic khác để mở rộng idea cho project.
  * Tích hợp thao tác thêm, xóa POI và tính lại route nhiều waypoint.
  * Reset itinerary đúng khi điểm đầu/cuối thay đổi và bảo vệ giao diện trước response cũ.
  * Hoàn thành audit ban đầu về Google Places và phác thảo data contract nhận diện POI.
* Sử dụng AWS CLI để thực hiện các thao tác cơ bản như:
  * Kiểm tra thông tin tài khoản & cấu hình
  * Lấy danh sách region
  * Xem dịch vụ EC2


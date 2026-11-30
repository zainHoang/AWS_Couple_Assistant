---
title: "Worklog Tuần 7"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---


### Mục tiêu tuần 7:

* Xây dựng Frontend nhập tuyến và quản lý origin, destination, coordinate.
* Tích hợp Routing API, hiển thị route và POI trên bản đồ.
* Đồng bộ marker với card kết quả và kiểm tra dữ liệu bất đồng bộ.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Thiết kế **Route Location Input** và **Route State & Coordinate Management**.<br>- Quản lý origin, destination và route stops trong state. | 26/10/2026 | 26/10/2026 |  |
| 3 | - Tích hợp **Routing API Integration**.<br>- Xử lý loading, lỗi API và polyline. | 27/10/2026 | 27/10/2026 |  |
| 4 | - Xây dựng **Route Map Display**.<br>- Đồng bộ viewport với origin và destination. | 28/10/2026 | 28/10/2026 |  |
| 5 | - Hiển thị **Route POI Results**.<br>- Đồng bộ **POI Marker & Card**, kiểm tra thao tác chọn tương ứng. | 29/10/2026 | 29/10/2026 |  |
| 6 | - Kiểm thử thay đổi origin, destination và route mới.<br>- Ghi nhận response cũ còn cập nhật giao diện sau request mới. | 30/10/2026 | 30/10/2026 |  |

### Kết quả đạt được tuần 7:



* Hiểu AWS là gì và nắm được các nhóm dịch vụ cơ bản:
  * Hiểu cơ bản cơ chế của EC2
  * Networking
  * Database
  * ...

* Biết thêm nhiều topic khác để mở rộng idea cho project.
  * Xây dựng luồng nhập điểm đầu, điểm cuối và quản lý tọa độ trên Frontend.
  * Tích hợp Routing API, hiển thị route và POI trên bản đồ.
  * Đồng bộ thao tác giữa marker và card, đồng thời xác định vấn đề stale request.
* Sử dụng AWS CLI để thực hiện các thao tác cơ bản như:
  * Kiểm tra thông tin tài khoản & cấu hình
  * Lấy danh sách region
  * Xem dịch vụ EC2


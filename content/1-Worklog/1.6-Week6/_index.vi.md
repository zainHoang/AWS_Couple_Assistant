---
title: "Worklog Tuần 6"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---


### Mục tiêu tuần 6:

* Hoàn thiện khoảng cách, detour và thứ tự tiến triển trên tuyến.
* Tích hợp ranking, candidate filtering và giới hạn kết quả.
* Kết nối Route POI Discovery với API Backend và kiểm thử các trường hợp biên.
* Tìm hiểu log và monitoring phục vụ kiểm tra ứng dụng.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Nghiên cứu **Distance & Detour Calculation**.<br>- Kiểm tra khoảng cách từ route đến POI và chi phí đi lệch tuyến. | 19/10/2026 | 19/10/2026 |  |
| 3 | - Xây dựng **Route Progress Ranking** và **POI Ranking Integration**.<br>- Kết hợp vị trí, khoảng cách và mức độ phù hợp. | 20/10/2026 | 20/10/2026 |  |
| 4 | - Hoàn thiện **Candidate Filtering**, **Candidate Limit** và tích hợp Route POI Discovery.<br>- Bảo đảm số lượng kết quả ổn định. | 21/10/2026 | 21/10/2026 |  |
| 5 | - Viết kiểm thử cho route ngắn, route dài, tuyến không có POI và POI gần nhiều đoạn route.<br>- Rà soát hiệu năng. | 22/10/2026 | 22/10/2026 |  |
| 6 | - Đọc tài liệu CloudWatch và theo dõi log ở mức cơ bản.<br>- Cập nhật tài liệu API, chuẩn bị tích hợp Frontend. | 23/10/2026 | 23/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html> |

### Kết quả đạt được tuần 6:



* Hiểu AWS là gì và nắm được các nhóm dịch vụ cơ bản:
  * Hiểu cơ bản cơ chế của EC2
  * Networking
  * Database
  * ...

* Biết thêm nhiều topic khác để mở rộng idea cho project.
  * Hoàn thiện các bước tính detour, khoảng cách và tiến độ POI trên route.
  * Tích hợp ranking, lọc ứng viên và giới hạn số lượng POI trả về.
  * Kiểm thử nhiều loại tuyến, ghi nhận trường hợp biên và biết cách dùng log hỗ trợ kiểm tra Backend.
* Sử dụng AWS CLI để thực hiện các thao tác cơ bản như:
  * Kiểm tra thông tin tài khoản & cấu hình
  * Lấy danh sách region
  * Xem dịch vụ EC2


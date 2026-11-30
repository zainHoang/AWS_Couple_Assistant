---
title: "Worklog Tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---


### Mục tiêu tuần 9:

* Triển khai Google Places Identity Resolution.
* Xây dựng provider, matching engine và Selected POI Resolution.
* Lưu identity, cache và kiểm thử integration theo data contract.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Xây dựng **Google Places Provider** theo data contract.<br>- Tách phần gọi provider khỏi logic domain để dễ kiểm thử. | 09/11/2026 | 09/11/2026 | <https://developers.google.com/maps/documentation/places/web-service/overview> |
| 3 | - Triển khai **POI Matching Engine**.<br>&emsp; + So sánh tên, tọa độ, địa chỉ và provider identifier.<br>&emsp; + Xử lý nhiều ứng viên hoặc không có kết quả. | 10/11/2026 | 10/11/2026 |  |
| 4 | - Xử lý **Selected POI Resolution**.<br>- Kiểm tra dữ liệu khi POI OSM và Google Places khác nhau. | 11/11/2026 | 11/11/2026 |  |
| 5 | - Xây dựng **POI Identity Persistence & Cache**.<br>- Xác định cache key, thời hạn và dữ liệu cần lưu. | 12/11/2026 | 12/11/2026 |  |
| 6 | - Thực hiện **Google Places Integration QA** với POI trùng tên, khác tọa độ và thiếu địa chỉ.<br>- Rà soát IAM role, secret và log lỗi. | 13/11/2026 | 13/11/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html> |

### Kết quả đạt được tuần 9:



* Hiểu AWS là gì và nắm được các nhóm dịch vụ cơ bản:
  * Hiểu cơ bản cơ chế của EC2
  * Networking
  * Database
  * ...

* Biết thêm nhiều topic khác để mở rộng idea cho project.
  * Tách provider Google Places khỏi logic POI nội bộ và xây dựng matching đa thuộc tính.
  * Hoàn thiện luồng resolve POI được chọn cùng bước lưu identity/cache.
  * Kiểm thử được dữ liệu không đồng nhất và xác định yêu cầu phân quyền cho integration.
* Sử dụng AWS CLI để thực hiện các thao tác cơ bản như:
  * Kiểm tra thông tin tài khoản & cấu hình
  * Lấy danh sách region
  * Xem dịch vụ EC2


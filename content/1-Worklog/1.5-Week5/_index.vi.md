---
title: "Worklog Tuần 5"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---


### Mục tiêu tuần 5:

* Xây dựng nền tảng Route-Based POI Discovery ở Backend.
* Nghiên cứu route sampling, tìm POI, chuẩn hóa và lọc dữ liệu.
* Xử lý POI nằm ngoài corridor và các bản ghi trùng lặp.
* Tìm hiểu S3 và IAM permission cho static asset.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Phân tích origin, destination và polyline.<br>- Thiết kế cách lấy các điểm mẫu dọc tuyến. | 12/10/2026 | 12/10/2026 |  |
| 3 | - Xây dựng **Route Sampling** và **POI Discovery Along Route**.<br>- Kiểm tra bán kính tìm kiếm tại các điểm mẫu. | 13/10/2026 | 13/10/2026 |  |
| 4 | - Triển khai **POI Normalization**.<br>&emsp; + Chuẩn hóa tên, địa chỉ, tọa độ và loại POI.<br>&emsp; + Xử lý dữ liệu không hợp lệ. | 14/10/2026 | 14/10/2026 |  |
| 5 | - Xây dựng **POI Filtering**, **Route Corridor Filtering** và **Duplicate POI Handling**.<br>- Đánh giá ảnh hưởng của corridor. | 15/10/2026 | 15/10/2026 |  |
| 6 | - Kiểm thử nhiều tuyến và số lượng POI.<br>- Nghiên cứu S3 bucket, object và IAM permission. | 16/10/2026 | 16/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html> |

### Kết quả đạt được tuần 5:



* Hiểu AWS là gì và nắm được các nhóm dịch vụ cơ bản:
  * Hiểu cơ bản cơ chế của EC2
  * Networking
  * Database
  * ...

* Biết thêm nhiều topic khác để mở rộng idea cho project.
  * Xây dựng quy trình lấy mẫu tuyến và tìm POI dọc tuyến.
  * Chuẩn hóa dữ liệu trước khi lọc, đồng thời xử lý POI ngoài corridor và bản ghi trùng.
  * Hiểu cách S3 và IAM có thể hỗ trợ lưu trữ tài nguyên khi triển khai.
* Sử dụng AWS CLI để thực hiện các thao tác cơ bản như:
  * Kiểm tra thông tin tài khoản & cấu hình
  * Lấy danh sách region
  * Xem dịch vụ EC2


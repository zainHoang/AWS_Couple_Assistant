---
title: "Worklog Tuần 4"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---


### Mục tiêu tuần 4:

* Phân tích tính toàn vẹn của dữ liệu POI và cách đồng bộ với Google Maps.
* Sửa lỗi dữ liệu địa điểm, cập nhật URL Builder và kiểm tra điều hướng.
* Tìm hiểu VPC, subnet và security group phục vụ triển khai Backend.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Phân tích schema POI, tên, địa chỉ, latitude/longitude.<br>- Ghi nhận dữ liệu thiếu tọa độ hoặc không nhất quán. | 05/10/2026 | 05/10/2026 |  |
| 3 | - Thực hiện **POI & Google Maps Investigation**.<br>- Đối chiếu URL tìm kiếm, URL chỉ đường và dữ liệu POI. | 06/10/2026 | 06/10/2026 | <https://developers.google.com/maps/documentation/urls/get-started> |
| 4 | - Triển khai **Fix POI Data Integrity**.<br>&emsp; + Chuẩn hóa địa điểm.<br>&emsp; + Kiểm tra tọa độ và địa chỉ trước khi lưu. | 07/10/2026 | 07/10/2026 |  |
| 5 | - Cập nhật **Google Maps Navigation Accuracy** và URL Builder.<br>- Đồng bộ điểm đến khi mở Google Maps từ POI. | 08/10/2026 | 08/10/2026 | <https://developers.google.com/maps/documentation/urls/get-started> |
| 6 | - Kiểm thử POI hợp lệ, thiếu dữ liệu và thay đổi tọa độ.<br>- Đọc tài liệu VPC, subnet và security group. | 09/10/2026 | 09/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html> |

### Kết quả đạt được tuần 4:



* Hiểu AWS là gì và nắm được các nhóm dịch vụ cơ bản:
  * Hiểu cơ bản cơ chế của EC2
  * Networking
  * Database
  * ...

* Biết thêm nhiều topic khác để mở rộng idea cho project.
  * Xác định và xử lý các vấn đề chính về tính toàn vẹn dữ liệu POI.
  * Cập nhật liên kết Google Maps để điểm đến bám sát POI được chọn.
  * Kiểm tra các trường hợp điều hướng cơ bản và nắm kiến thức nền về VPC.
* Sử dụng AWS CLI để thực hiện các thao tác cơ bản như:
  * Kiểm tra thông tin tài khoản & cấu hình
  * Lấy danh sách region
  * Xem dịch vụ EC2


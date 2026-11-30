---
title: "Worklog Tuần 3"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---


### Mục tiêu tuần 3:

* Làm quen với kiến trúc Backend và cấu hình của CoupleLife AI.
* Tách môi trường test, database test và dữ liệu phát triển.
* Rà soát SECRET_KEY, AI configuration và liên hệ với kiến thức quản lý secret trên AWS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Đọc cấu trúc Backend, module cấu hình và luồng khởi tạo ứng dụng.<br>- Lập danh sách biến môi trường và phạm vi ảnh hưởng. | 28/09/2026 | 28/09/2026 |  |
| 3 | - Tham gia sự kiện AWS Cloud and AI Day Ha Noi<br>- Nghiên cứu tách database test khỏi môi trường phát triển.<br>&emsp; + Kiểm tra connection string và database initialization.<br>&emsp; + Xác định nguy cơ test ghi nhầm dữ liệu thật. | 29/09/2026 | 29/09/2026 |  |
| 4 | - Triển khai **Test Database Isolation**.<br>- Kiểm tra test luôn sử dụng database riêng. | 30/09/2026 | 30/09/2026 |  |
| 5 | - Rà soát **Production SECRET_KEY** và cách nạp secret từ environment.<br>- Nghiên cứu IAM, Secrets Manager và least privilege. | 01/10/2026 | 01/10/2026 | <https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html> |
| 6 | - Hoàn thiện **AI Configuration** cho từng môi trường.<br>- Kiểm thử trường hợp thiếu hoặc sai cấu hình. | 02/10/2026 | 02/10/2026 |  |

### Kết quả đạt được tuần 3:

.

* Hiểu AWS là gì và nắm được các nhóm dịch vụ cơ bản:
  * Hiểu cơ bản cơ chế của EC2
  * Networking
  * Database
  * ...

* Biết thêm nhiều topic khác để mở rộng idea cho project.
  * Hiểu các thành phần cấu hình chính và luồng khởi tạo Backend.
  * Phân biệt database test với database phát triển và kiểm tra được khả năng cô lập dữ liệu.
  * Rà soát được SECRET_KEY, AI configuration và mối liên hệ với Secrets Manager trên AWS
* Sử dụng AWS CLI để thực hiện các thao tác cơ bản như:
  * Kiểm tra thông tin tài khoản & cấu hình
  * Lấy danh sách region
  * Xem dịch vụ EC2


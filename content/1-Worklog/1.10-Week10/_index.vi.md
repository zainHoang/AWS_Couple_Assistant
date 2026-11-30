---
title: "Worklog Tuần 10"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---


### Mục tiêu tuần 10:

* Xây dựng kiến trúc Hybrid POI Intelligence kết hợp OSM và Google Places.
* Chuẩn hóa category, enrichment và đánh giá chất lượng POI.
* Tích hợp ranking theo category, user intent, route và xử lý xung đột dữ liệu.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Nghiên cứu **Hybrid POI Intelligence Architecture**.<br>- Phân tách dữ liệu nguồn, identity và dữ liệu phục vụ ranking. | 16/11/2026 | 16/11/2026 |  |
| 3 | - Triển khai **POI Category Canonicalization** và **OSM POI Normalization**.<br>- Ánh xạ category về nhóm canonical dùng chung. | 17/11/2026 | 17/11/2026 |  |
| 4 | - Tích hợp **Google Places Identity Integration**, **POI Identity Matching** và **Hybrid POI Data Enrichment**. | 18/11/2026 | 18/11/2026 |  |
| 5 | - Xây dựng **POI Quality Scoring**, **Category-based Ranking** và **User Intent-based Ranking**.<br>- Kết hợp điểm chất lượng với nhu cầu người dùng. | 19/11/2026 | 19/11/2026 |  |
| 6 | - Bổ sung **Route-based Ranking**, **POI Recommendation Priority** và **POI Deduplication & Conflict Resolution**.<br>- Kiểm tra thứ tự gợi ý. | 20/11/2026 | 20/11/2026 |  |

### Kết quả đạt được tuần 10:



* Hiểu AWS là gì và nắm được các nhóm dịch vụ cơ bản:
  * Hiểu cơ bản cơ chế của EC2
  * Networking
  * Database
  * ...

* Biết thêm nhiều topic khác để mở rộng idea cho project.
  * Xác định vai trò của OSM, Google Places và lớp identity trong Hybrid POI Intelligence.
  * Chuẩn hóa category và dữ liệu POI trước khi tính điểm.
  * Tích hợp tiêu chí chất lượng, category, user intent và route vào ranking.
  * Xử lý các trường hợp trùng lặp hoặc xung đột dữ liệu giữa các nguồn.
* Sử dụng AWS CLI để thực hiện các thao tác cơ bản như:
  * Kiểm tra thông tin tài khoản & cấu hình
  * Lấy danh sách region
  * Xem dịch vụ EC2


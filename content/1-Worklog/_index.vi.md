---
title: "Nhật ký công việc"
date: 2026-09-17
weight: 1
chapter: false
pre: " <b> 1. </b> "
---


**Trong trang này** bạn sẽ theo dõi toàn bộ nhật ký công việc (worklog) được thực hiện trong suốt **11 tuần** thực tập, tổng hợp chi tiết các mục tiêu và kết quả triển khai theo từng tuần.

Thông thường và cũng là tiêu chuẩn, một worklog được thực hiện trong khoảng 3 tháng (trong suốt thời gian thực tập) với nội dung các tuần như sau:

**Tuần 1:** [Làm quen với AWS, dịch vụ cơ bản, Console, CLI và EC2](1.1-week1/)
* Làm quen với các thành viên trong FCAJ và tìm hiểu quy định, nội quy tại đơn vị thực tập.
* Tìm hiểu tổng quan về AWS và các nhóm dịch vụ cơ bản (Compute, Storage, Networking, Database).
* Thực hành tạo tài khoản AWS Free Tier, cài đặt và cấu hình AWS CLI.
* Tìm hiểu EC2 cơ bản (Instance Types, AMI, EBS, Elastic IP) và thực hành kết nối remote SSH.

**Tuần 2:** [Tìm hiểu S3 Buckets, thảo luận Project và đào sâu cấu hình EC2](1.2-week2/)
* Nghiên cứu lý thuyết về AWS S3 Buckets và Objects.
* Thảo luận với team tại văn phòng công ty AWS về định hướng chủ đề và kiến thức project.
* Sử dụng AWS Management Console & AWS CLI để thao tác với các dịch vụ AWS cơ bản.
* Đào sâu các thông số cấu hình EC2 Instance (Ubuntu Linux, 2 vCPU, 4 GB RAM, 30 GB storage, Public IP).

**Tuần 3:** [Phân tích kiến trúc Backend, cô lập Test Database và quản lý Secret](1.3-week3/)
* Đọc cấu trúc Backend, module cấu hình và luồng khởi tạo ứng dụng CoupleLife AI.
* Tham gia sự kiện AWS Cloud and AI Day Ha Noi & nghiên cứu tách môi trường/database test.
* Triển khai cô lập dữ liệu thử nghiệm (Test Database Isolation), đảm bảo test không ghi đè dữ liệu thật.
* Rà soát Production SECRET_KEY, AI Configuration và nghiên cứu phân quyền IAM, AWS Secrets Manager.

**Tuần 4:** [Phân tích tính toàn vẹn POI, chuẩn hóa Google Maps và tìm hiểu VPC](1.4-week4/)
* Phân tích schema POI, ghi nhận các trường hợp dữ liệu bị thiếu tọa độ hoặc không nhất quán.
* Nghiên cứu Google Maps Navigation Accuracy, đối chiếu URL tìm kiếm/chỉ đường và xây dựng URL Builder.
* Triển khai xử lý tính toàn vẹn dữ liệu POI (Fix POI Data Integrity) và kiểm định tọa độ trước khi lưu.
* Kiểm thử các kịch bản điều hướng POI hợp lệ/thiếu dữ liệu và đọc tài liệu nền tảng VPC, Subnet, Security Group.

**Tuần 5:** [Xây dựng thuật toán Route-Based POI Discovery và phân quyền S3/IAM](1.5-week5/)
* Thiết kế và xây dựng cơ chế lấy mẫu tuyến (Route Sampling) & tìm POI dọc tuyến.
* Triển khai chuẩn hóa dữ liệu POI (POI Normalization) về tên, địa chỉ, tọa độ và loại POI.
* Lọc POI theo hành lang tuyến (Route Corridor Filtering) và xử lý các bản ghi POI trùng lặp.
* Kiểm thử thuật toán trên nhiều lộ trình và nghiên cứu quản lý static assets với S3 Bucket & IAM permissions.

**Tuần 6:** [Tính toán Detour, tích hợp Ranking POI và theo dõi CloudWatch](1.6-week6/)
* Nghiên cứu và triển khai tính toán khoảng cách & độ lệch tuyến (Distance & Detour Calculation).
* Xây dựng thứ tự tiến trình tuyến (Route Progress Ranking) và tích hợp thuật toán xếp hạng POI.
* Hoàn thiện bộ lọc ứng viên (Candidate Filtering) và giới hạn số lượng kết quả POI trả về.
* Kiểm thử các trường hợp biên (tuyến ngắn, tuyến dài, tuyến không POI) và tìm hiểu theo dõi log bằng CloudWatch.

**Tuần 7:** [Phát triển Frontend Route Input, tích hợp Routing API và bản đồ tương tác](1.7-week7/)
* Thiết kế giao diện nhập tuyến (Route Location Input) và quản lý state tọa độ origin, destination, stops.
* Tích hợp Routing API, xử lý trạng thái loading, lỗi API và hiển thị polyline đường đi.
* Xây dựng bản đồ hiển thị route (Route Map Display) và đồng bộ viewport theo điểm đầu/cuối.
* Hiển thị kết quả POI, đồng bộ tương tác giữa POI Markers trên bản đồ với Cards kết quả và xử lý stale request.

**Tuần 8:** [Quản lý Itinerary, tính lại Route và audit Google Places Identity](1.8-week8/)
* Triển khai tính năng thêm/xóa POI vào hành trình (Itinerary) và duy trì điểm origin/destination.
* Xây dựng cơ chế tính toán lại tuyến đa điểm dừng (Multi-Waypoint Route Recalculation) khi thay đổi stops.
* Triển khai bảo vệ chống phản hồi cũ (Stale Request Protection) và reset hành trình khi đổi điểm đầu/cuối.
* Audit dịch vụ Google Places API, chính sách lưu trữ dữ liệu và thiết kế POI Identity Data Contract.

**Tuần 9:** [Triển khai Google Places Provider, POI Matching Engine và Cache](1.9-week9/)
* Xây dựng Google Places Provider tuân thủ data contract và tách biệt khỏi logic domain.
* Triển khai POI Matching Engine dựa trên so sánh tên, tọa độ, địa chỉ và provider identifier.
* Triển khai Selected POI Resolution để xử lý sự lệch dữ liệu giữa OpenStreetMap (OSM) và Google Places.
* Xây dựng cơ chế lưu trữ POI Identity & Cache và thực hiện kiểm thử tích hợp (Integration QA).

**Tuần 10:** [Thiết kế kiến trúc Hybrid POI Intelligence và Ranking đa tiêu chí](1.10-week10/)
* Xây dựng kiến trúc Hybrid POI Intelligence phân tách dữ liệu nguồn (OSM + Google Places) và identity layer.
* Triển khai chuẩn hóa danh mục (Category Canonicalization) và chấm điểm chất lượng POI (Quality Scoring).
* Tích hợp ranking đa tiêu chí dựa trên Category, User Intent, Route đặc thù và độ ưu tiên gợi ý.
* Xây dựng cơ chế loại bỏ trùng lặp (Deduplication) và giải quyết xung đột dữ liệu giữa các nguồn.

**Tuần 11:** [Hoàn thiện Itinerary Optimization, Two-Opt và kiểm tra xung đột](1.11-week11/)
* Xây dựng nền tảng Itinerary Optimization, hỗ trợ sắp xếp thủ công, kéo-thả (Drag-and-Drop) và bàn phím.
* Triển khai tối ưu điểm dừng trung gian dựa trên tiến độ tuyến (Route Progress) và thuật toán Two-Opt.
* Xây dựng cơ chế kiểm tra lịch trình (Schedule Validation), phát hiện xung đột và đề xuất xử lý (Accept/Reject).
* Đồng bộ toàn bộ Itinerary, Route và bản đồ; bổ sung Stale Revision Protection và tổng duyệt tích hợp.
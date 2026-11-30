---
title: "Các bài blogs đã đăng"
date: 2026-11-27
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Tại đây sẽ là phần liệt kê, giới thiệu các blogs mà các bạn đã đăng trên [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj). Ví dụ:

###  [Blog 1 - AWS Lambda + SQS: Chỉ một message lỗi, vì sao cả batch phải xử lý lại?](3.1-Blog1/)
Blog này giải thích cơ chế Event Source Mapping mặc định khi kết nối Amazon SQS Standard với AWS Lambda, phân tích nguyên nhân khiến một message lỗi (poison-pill message) có thể khiến toàn bộ batch 10 messages bị retry lại. Bài viết hướng dẫn chi tiết cách áp dụng Partial Batch Response (`ReportBatchItemFailures`) kết hợp với Idempotency và Dead-Letter Queue (DLQ) để tối ưu lần xử lý và bảo vệ tính đúng đắn của dữ liệu.

###  [Blog 2 - AWS S3: Đã cấu hình Lifecycle để xóa dữ liệu, vì sao vẫn có thể bị tính phí lưu trữ?](3.2-Blog2/)
Blog này phân tích cơ chế tương tác giữa S3 Versioning và Lifecycle Expiration rules, giải thích nguyên nhân làm Object Count tăng từ 100 lên 200 do S3 tạo Delete Marker và chuyển phiên bản cũ thành Noncurrent Version [1-5]. Bài viết hướng dẫn các điểm quan trọng cần rà soát như timeline tính thời gian, các chỉ số trên S3 Storage Lens và cách cấu hình bộ lọc rule để tránh bị tính phí lưu trữ ngoài ý muốn [6-9].

###  [Blog 3 - AWS API Gateway: Cấu hình Authorizer Caching sai cách có thể cho phép user thường truy cập Admin API như thế nào?](3.3-Blog3/)
Blog này phân tích rủi ro bảo mật tiềm ẩn khi bật Authorizer Caching cho Lambda Authorizer (Simple Response) trên API Gateway HTTP API [10-12]. Việc thiết lập Identity Source chỉ dựa vào token Authorization mà thiếu `$context.routeKey` khiến kết quả Allow từ route người dùng thường bị sử dụng lại cho route Admin [13-16]. Bài viết cung cấp 3 giải pháp khắc phục gồm bổ sung `$context.routeKey`, chuyển sang IAM Policy response và siết chặt kiểm soát phân quyền tại Backend [17-20].
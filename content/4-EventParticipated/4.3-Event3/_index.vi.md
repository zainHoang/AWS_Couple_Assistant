---
title: "Event 3"
date: 2026-11-14
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

**# Bài thu hoạch “From Prototype to Production”**

**### Mục Đích Của Sự Kiện**
- Tìm hiểu quy trình phát triển và vận hành ứng dụng AI từ bản thử nghiệm (prototype) đến môi trường sản xuất thực tế (production).
- Giới thiệu các kiến trúc AI trên AWS bao gồm Amazon Bedrock AgentCore, RAG (Retrieval-Augmented Generation), bảo mật, giám sát và vận hành ứng dụng.
- Hướng dẫn thiết kế hệ thống AI đảm bảo các tiêu chuẩn về an toàn bảo mật, khả năng mở rộng, độ tin cậy và tối ưu chi phí vận hành.

**### Danh Sách Diễn Giả**
- Các chuyên gia giải pháp (Solutions Architects) và chuyên gia AI/Cloud từ AWS.

**### Nội Dung Nổi Bật**

**#### 1. Chuyển đổi từ Prototype sang Môi trường Production**
- **Bảo mật (Security)**: Quản lý quyền truy cập và bảo vệ dữ liệu ứng dụng với AWS IAM và AWS KMS.
- **Khả năng mở rộng (Scalability)**: Sử dụng Load Balancing và Auto Scaling để xử lý linh hoạt khi lưu lượng truy cập thay đổi.
- **Độ tin cậy (Reliability)**: Phối hợp health check, xử lý lỗi và cơ chế khôi phục nhằm giảm thiểu gián đoạn dịch vụ.
- **Tối ưu chi phí (Cost Optimization)**: Lựa chọn hạ tầng và mô hình AI phù hợp với nhu cầu thay vì luôn chọn model lớn nhất.

**#### 2. Khám phá Amazon Bedrock AgentCore**
- **Runtime**: Môi trường thực thi và quản lý toàn bộ vòng đời của AI Agent.
- **Gateway**: Hỗ trợ Agent kết nối an toàn tới các công cụ và API bên ngoài.
- **Memory**: Duy trì ngữ cảnh và lưu trữ thông tin qua nhiều lượt tương tác với người dùng.
- **Tích hợp hệ thống**: Mô hình kết nối hệ thống nội bộ sẵn có với các thành phần AI trên AWS mà không cần di chuyển toàn bộ lên cloud.

**#### 3. RAG và Truy vấn Tài liệu (Retrieval-Augmented Generation)**
- **Chuẩn bị & Đánh chỉ mục (Indexing)**: Chia nhỏ tài liệu và sử dụng embedding model chuyển đổi thành vector để tìm kiếm ngữ nghĩa.
- **Truy vấn & Sinh câu trả lời (Retrieval & Generation)**: Trích xuất các đoạn văn bản liên quan làm ngữ cảnh (context) cho LLM tạo phản hồi.
- **Đánh giá hệ thống RAG**: Việc cung cấp tài liệu không đảm bảo 100% câu trả lời đúng; cần kiểm thử độc lập cả chất lượng truy xuất (retrieval) và độ chính xác của câu trả lời.

**#### 4. Kiểm soát hành động của AI Agent**
- **Định tuyến Multi-Agent**: Tổ chức nhiều Agent chuyên biệt (xử lý tài liệu, tra cứu, soạn thảo) thông qua luồng routing với FastAPI & Strands.
- **Cơ chế Human-in-the-loop**: Đối với các tác vụ làm thay đổi dữ liệu (như gửi ticket), Agent tạo bản thảo nhưng cần con người phê duyệt trước khi thực thi.
- **Phân quyền tối thiểu (Least Privilege)**: Cấp cho Agent đúng các quyền và công cụ cần thiết cho tác vụ được giao.

**#### 5. Giám sát và Vận hành Ứng dụng AI trên AWS**
- **Kiến trúc hạ tầng**: Sử dụng Amazon ECR (lưu container image), Amazon ECS với AWS Fargate (chạy ứng dụng), ALB (phân phối lưu lượng), Secrets Manager và AWS Budgets.
- **Quan sát hệ thống với Langfuse**: Tracing chi tiết từng bước thực thi (retrieval, gọi model, gọi tool) giúp nhanh chóng xác định nguyên nhân gốc rễ khi gặp lỗi hoặc xử lý chậm.

**### Những Gì Học Được**

**#### Tư Duy Thiết Kế**
- **Production-first Mindset**: Thiết kế ứng dụng AI hướng tới khả năng vận hành lâu dài ngay từ đầu chứ không chỉ dừng ở bản demo.
- **Shift-left Security & Cost**: Đưa bảo mật, khả năng mở rộng và ngân sách vào cân nhắc ngay trong giai đoạn thiết kế kiến trúc.
- **Human Oversight**: Giữ sự kiểm soát của con người đối với các hành động quan trọng do AI khởi tạo.

**#### Kiến Trúc Kỹ Thuật**
- **Hệ thống AI Agent hoàn chỉnh**: Một hệ thống AI Agent cần phối hợp giữa Runtime, Gateway, Memory và cơ chế phân quyền chặt chẽ.
- **Đánh giá RAG 2 chiều**: Cần đo lường cả hiệu quả của bước tìm kiếm văn bản và chất lượng tổng hợp của mô hình.
- **Distributed Tracing**: Sử dụng công cụ theo dõi như Langfuse để hiểu rõ luồng thực thi và cải thiện hiệu năng AI.

**### Ứng Dụng Vào Công Việc (LoveSpot Project)**
- **Đảm bảo tính chính xác dữ liệu**: Đánh giá và xác minh thông tin địa điểm trước khi gợi ý cho người dùng.
- **Xử lý lỗi AI (Error Handling)**: Xây dựng cơ chế xử lý ngoại lệ khi AI service gián đoạn để tránh ảnh hưởng toàn bộ hệ thống backend.
- **Theo dõi hiệu năng**: Giám sát thời gian phản hồi để tối ưu trải nghiệm người dùng khi tìm kiếm địa điểm và lập hành trình.
- **Quản lý bảo mật & chi phí**: Áp dụng nạp secret an toàn và quản lý ngân sách hạ tầng AWS hiệu quả.

**### Trải nghiệm trong event**
Tham gia session **“From Prototype to Production”** giúp tôi có cái nhìn toàn diện và thực tế về quy trình đưa một ứng dụng AI từ bản thử nghiệm ra thị trường. Một số trải nghiệm nổi bật:

**#### Học hỏi từ các diễn giả có chuyên môn cao**
- Tiếp thu các góc nhìn chuẩn mực về cách xây dựng kiến trúc AI bảo mật, tin cậy và tối ưu chi phí trên AWS.
- Hiểu rõ lý do một ứng dụng chạy tốt trong môi trường thử nghiệm vẫn cần xử lý nhiều bài toán hạ tầng trước khi phục vụ người dùng thật.

**#### Trải nghiệm kỹ thuật thực tế**
- Hiểu sâu về bộ thành phần của Amazon Bedrock AgentCore (Runtime, Gateway, Memory).
- Nắm vững quy trình 2 bước của RAG và phương pháp kiểm thử độ chính xác từ truy xuất đến sinh câu trả lời.
- Tìm hiểu mô hình điều phối multi-agent kết hợp với cơ chế kiểm duyệt con người (Human-in-the-loop).

**#### Ứng dụng công cụ hiện đại**
- Trực tiếp tìm hiểu về **Langfuse** – công cụ hỗ trợ observability cho AI Agent thông qua distributed tracing.
- Nắm bắt mô hình triển khai container với Amazon ECR, ECS Fargate, ALB và quản lý secret bằng Secrets Manager.

**#### Bài học rút ra**
- Việc làm cho tính năng AI hoạt động mới chỉ là bước đầu; việc duy trì độ tin cậy, bảo mật và khả năng kiểm soát mới là yếu tố quyết định khi vận hành thực tế.

**#### Một số hình ảnh khi tham gia sự kiện**
* Thêm các hình ảnh của các bạn tại đây

> Tổng thể, sự kiện không chỉ mang lại kiến thức kỹ thuật về AWS mà còn giúp tôi thay đổi tư duy về thiết kế và vận hành các sản phẩm AI thực tế.

![Ảnh 1](14.11.1.jpg)
![Ảnh 2](14.11.2.jpg)
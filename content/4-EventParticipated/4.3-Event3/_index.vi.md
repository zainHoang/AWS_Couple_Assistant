---
title: "Event 3 - From Prototype to Production"
date: 2026-11-14
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

### Giới thiệu sự kiện
Vào ngày **14/11/2026**, em đã tham gia buổi chia sẻ kỹ thuật **“From Prototype to Production”** được trình bày bởi các chuyên gia giải pháp từ AWS.

Sự kiện tập trung vào toàn bộ quy trình phát triển, triển khai và vận hành các ứng dụng AI thực tế trên môi trường sản xuất (production). Các nội dung trọng tâm bao gồm **Amazon Bedrock AgentCore**, **Retrieval-Augmented Generation (RAG)**, **điều phối Multi-Agent**, **cơ chế Human-in-the-Loop** và **giám sát ứng dụng AI (Observability)**.

Thông qua các bài trình bày, em đã tiếp thu được nhiều tư duy và giải pháp thiết thực để đưa một ứng dụng AI từ bản thử nghiệm demo tiến tới môi trường vận hành an toàn, tin cậy và tối ưu chi phí.

### 1. Mục đích của sự kiện
- Tìm hiểu quy trình chuyển đổi ứng dụng AI từ bản thử nghiệm (prototype) sang môi trường sản xuất thực tế (production).
- Giới thiệu các kiến trúc AI nâng cao trên AWS bao gồm Amazon Bedrock AgentCore (Runtime, Gateway, Memory), phương pháp đánh giá RAG, bảo mật và vận hành hệ thống.
- Hướng dẫn thiết kế hệ thống AI đáp ứng các tiêu chuẩn về an toàn bảo mật, khả năng mở rộng, độ tin cậy và tối ưu chi phí hạ tầng.

### 2. Chuyển đổi từ Prototype sang môi trường Production
Tạo ra một bản demo AI hoạt động chỉ là bước đầu tiên. Khi đưa vào vận hành thực tế, hệ thống cần giải quyết các trụ cột chính:
- **Bảo mật (Security):** Quản lý quyền truy cập và bảo vệ dữ liệu ứng dụng với AWS IAM và AWS KMS.
- **Khả năng mở rộng (Scalability):** Sử dụng Load Balancing và Auto Scaling để xử lý linh hoạt khi lưu lượng truy cập thay đổi.
- **Độ tin cậy (Reliability):** Phối hợp health check, xử lý lỗi và cơ chế khôi phục nhằm giảm thiểu gián đoạn dịch vụ.
- **Tối ưu chi phí (Cost Optimization):** Lựa chọn hạ tầng và mô hình AI phù hợp với nhu cầu thay vì luôn chọn mô hình lớn nhất.

### 3. Khám phá Amazon Bedrock AgentCore
Buổi chia sẻ đã phân tích sâu bộ thành phần kiến trúc của **Amazon Bedrock AgentCore**:
- **Runtime:** Môi trường thực thi và quản lý toàn bộ vòng đời của AI Agent.
- **Gateway:** Hỗ trợ Agent kết nối an toàn tới các công cụ, API và dịch vụ bên ngoài.
- **Memory:** Duy trì ngữ cảnh và lưu trữ thông tin qua nhiều lượt tương tác với người dùng.
- **Tích hợp hệ thống:** Mô hình kết nối hệ thống nội bộ sẵn có với các thành phần AI trên AWS mà không cần di chuyển toàn bộ lên cloud.

### 4. RAG và truy vấn tài liệu (Retrieval-Augmented Generation)
- **Chuẩn bị & Đánh chỉ mục (Indexing):** Chia nhỏ tài liệu và sử dụng embedding model chuyển đổi thành vector để tìm kiếm ngữ nghĩa.
- **Truy vấn & Sinh câu trả lời (Retrieval & Generation):** Trích xuất các đoạn văn bản liên quan làm ngữ cảnh (context) cho LLM tạo phản hồi.
- **Đánh giá hệ thống RAG:** Việc cung cấp tài liệu không đảm bảo 100% câu trả lời đúng. Cần kiểm thử độc lập cả chất lượng truy xuất (retrieval) và độ chính xác của câu trả lời.

### 5. Kiểm soát hành động của AI Agent
- **Định tuyến Multi-Agent:** Tổ chức nhiều Agent chuyên biệt (tra cứu, xử lý tài liệu, soạn thảo) thông qua luồng routing với FastAPI & Strands.
- **Cơ chế Human-in-the-loop:** Đối với các tác vụ làm thay đổi dữ liệu (như gửi ticket hoặc cập nhật database), Agent tạo bản thảo nhưng cần con người phê duyệt trước khi thực thi.
- **Phân quyền tối thiểu (Least Privilege):** Cấp cho Agent đúng các quyền và công cụ cần thiết cho tác vụ được giao.

### 6. Giám sát và vận hành ứng dụng AI trên AWS
- **Kiến trúc hạ tầng:** Sử dụng Amazon ECR (lưu container image), Amazon ECS với AWS Fargate (chạy ứng dụng), ALB (phân phối lưu lượng), Secrets Manager và AWS Budgets.
- **Quan sát hệ thống với Langfuse:** Tracing chi tiết từng bước thực thi (retrieval, gọi model, gọi tool) giúp nhanh chóng xác định nguyên nhân gốc rễ khi gặp lỗi hoặc xử lý chậm.

### 7. Bài học rút ra & Thay đổi tư duy
- **Production-First Mindset:** Thiết kế ứng dụng AI hướng tới khả năng vận hành lâu dài ngay từ đầu chứ không chỉ dừng ở bản demo.
- **Shift-Left Security & Cost:** Đưa bảo mật, phân quyền IAM, khả năng mở rộng và ngân sách vào cân nhắc ngay trong giai đoạn thiết kế kiến trúc.
- **Human Oversight:** Giữ sự kiểm soát của con người đối với các hành động quan trọng do AI khởi tạo.
- **Đánh giá RAG 2 chiều:** Đo lường độc lập cả hiệu quả của bước tìm kiếm văn bản và chất lượng tổng hợp của mô hình.
- **Distributed Tracing:** Sử dụng công cụ theo dõi như Langfuse để hiểu rõ luồng thực thi và cải thiện hiệu năng AI.

### 8. Ứng dụng vào dự án cá nhân (LoveSpot Project)
- **Đảm bảo tính chính xác dữ liệu:** Đánh giá và xác minh thông tin địa điểm trước khi gợi ý cho người dùng.
- **Xử lý lỗi AI (Error Handling):** Xây dựng cơ chế xử lý ngoại lệ khi AI service gián đoạn để tránh ảnh hưởng toàn bộ hệ thống backend.
- **Theo dõi hiệu năng:** Giám sát thời gian phản hồi để tối ưu trải nghiệm người dùng khi tìm kiếm địa điểm và lập hành trình.
- **Quản lý bảo mật & chi phí:** Áp dụng nạp secret an toàn và quản lý ngân sách hạ tầng AWS hiệu quả.

### 9. Trải nghiệm và cảm nhận tại sự kiện
Tham gia session giúp em có cái nhìn toàn diện và thực tế về quy trình đưa một ứng dụng AI từ bản thử nghiệm ra thị trường. Lắng nghe trực tiếp từ các AWS Solutions Architects giúp em hiểu rõ lý do một ứng dụng chạy tốt trong môi trường thử nghiệm vẫn cần xử lý nhiều bài toán hạ tầng và quản trị trước khi phục vụ người dùng thật.

### 10. Tổng kết
Việc làm cho tính năng AI hoạt động trong môi trường demo mới chỉ là bước đầu. Việc duy trì độ tin cậy, an toàn bảo mật, phân quyền và khả năng giám sát mới là yếu tố quyết định sự thành công khi vận hành thực tế.

### 11. Hình ảnh tại sự kiện
Dưới đây là hình ảnh tham khảo tại sự kiện.

![Ảnh 1](14.11.1.jpg)
![Ảnh 2](14.11.2.jpg)

### Tóm tắt
Sự kiện **“From Prototype to Production” ngày 14/11/2026** không chỉ mang lại kiến thức kỹ thuật sâu sắc về hệ sinh thái AWS AI mà còn giúp em hoàn thiện tư duy về thiết kế và vận hành các hệ thống cloud production.

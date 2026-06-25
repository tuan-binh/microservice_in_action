# Đề cương Chi tiết: Kiến thức & Gợi ý từng Lesson

Tài liệu này định nghĩa các kiến thức trọng tâm và định hướng sư phạm cho từng lesson, phục vụ làm prompt context cho Antigravity.

## Session 01: Định hướng môn học Microservice in Action

### Định hướng học tập đầu môn học:

- _Nội dung gốc:_ - Giới thiệu tổng quan về nội dung, kiến thức môn học
- _Nội dung gốc:_ - Tại sao cần học môn học này, không học hậu quả ra sao
- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Phân tích nghiệp vụ cốt lõi, chuẩn bị cấu trúc code mẫu bằng Spring Boot để sinh viên dễ dàng theo dõi.

---

## Session 02: Từ Monolithic đến Microservice

### Lesson 01 - Giới thiệu Monolithic Architecture (MLA)

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Hiểu rõ kiến trúc Monolithic. Trọng tâm: Xây dựng ứng dụng Java Web nguyên khối (Monolithic) phù hợp với năng lực hiện tại của sinh viên.

### Lesson 02 - Giới thiệu Service-Oriented Architecture (SOA)

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Phân tích nghiệp vụ cốt lõi, chuẩn bị cấu trúc code mẫu bằng Spring Boot để sinh viên dễ dàng theo dõi.

### Lesson 03 - Giới thiệu Microservice Architecture (MSA)

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Khái niệm Microservice. Nhấn mạnh việc nhận biết sự khác biệt giữa các dịch vụ, nhưng đồ án thực hành sẽ hướng về cấu trúc Monolithic theo định hướng giáo trình.

### Lesson 04 - Thiết kế Database cho dự án Microservice

- _Nội dung gốc:_ -> Gợi ý: áp dụng tư duy Database-per-service
- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Thiết kế CSDL (MySQL/PostgreSQL), mapping Entity. Triển khai các thao tác truy vấn động với JPA Specifications và Hibernate.

---

## Session 03: Configuration, Service Registration & Discovery

### Lesson 01 - Tổng quan về Spring Cloud trong Microservice

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Phân tích nghiệp vụ cốt lõi, chuẩn bị cấu trúc code mẫu bằng Spring Boot để sinh viên dễ dàng theo dõi.

### Lesson 02 - Giới thiệu về Centralized Configuration

- _Nội dung gốc:_ -> Gợi ý: Config Server trong Microservice (Git/Local)
- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Nắm bắt nguyên lý quản lý cấu hình tập trung (Centralized Configuration).

### Lesson 03 - Xây dựng Config Server trong Microservice

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Nắm bắt nguyên lý quản lý cấu hình tập trung (Centralized Configuration).

### Lesson 04 - Service Registration và Discovery trong Microservice

- _Nội dung gốc:_ -> Gợi ý: cấu hình Discovery Service/Eureka Server
- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Cơ chế Service Registration & Discovery để các module có thể tìm thấy nhau.

---

## Session 04: Thực hành cấu hình Config Server, Discovery Server

---

## Session 05: API Gateway, Load Balancing

### Lesson 01 - Giới thiệu về API Gateway trong Microservice

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Định tuyến API thông qua Spring Cloud Gateway, xử lý filter và bảo mật ở tầng Gateway.

### Lesson 02 - Cấu hình API Gateway với Spring Cloud Gateway

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Định tuyến API thông qua Spring Cloud Gateway, xử lý filter và bảo mật ở tầng Gateway.

### Lesson 03 - Giới thiệu về Load Balancing trong Microservice

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Phân tích nghiệp vụ cốt lõi, chuẩn bị cấu trúc code mẫu bằng Spring Boot để sinh viên dễ dàng theo dõi.

### Lesson 04 - Cấu hình Load Balancing với Spring Cloud LoadBalancer

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Phân tích nghiệp vụ cốt lõi, chuẩn bị cấu trúc code mẫu bằng Spring Boot để sinh viên dễ dàng theo dõi.

---

## Session 06: Giao tiếp đồng bộ với RestTemplate, FeignClient

### Lesson 01 - Giới thiệu về giao tiếp đồng bộ trong Microservice

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Giao tiếp giữa các module. **Yêu cầu bắt buộc**: Đưa kiến thức OpenFeign vào giảng dạy để gọi API, không chỉ dừng lại ở RestTemplate.

### Lesson 02 - Các công nghệ Service-to-service calls trong Microservice

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Phân tích nghiệp vụ cốt lõi, chuẩn bị cấu trúc code mẫu bằng Spring Boot để sinh viên dễ dàng theo dõi.

### Lesson 03 - Triển khai giao tiếp đồng bộ với RestTemplate (SpringWeb)

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Giao tiếp giữa các module. **Yêu cầu bắt buộc**: Đưa kiến thức OpenFeign vào giảng dạy để gọi API, không chỉ dừng lại ở RestTemplate.

### Lesson 04 - Triển khai giao tiếp đồng bộ với FeignClient (OpenFeign)

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Giao tiếp giữa các module. **Yêu cầu bắt buộc**: Đưa kiến thức OpenFeign vào giảng dạy để gọi API, không chỉ dừng lại ở RestTemplate.

---

## Session 07: Thực hành cấu hình API Gateway, giao tiếp đồng bộ với FeignClient

---

## Session 08: Mini Project tổng hợp

### Làm 1 đề kiểm tra 45 phút cho SV làm bài, lấy điểm cá nhân

- _Nội dung gốc:_ Làm 1 SRS cho Mini Project để SV làm bài, trình bày theo nhóm
- _Nội dung gốc:_ Làm 1 đề Mini Project để SV làm bài, trình bày theo nhóm
- _Nội dung gốc:_ Làm 1 link Git Demo cho Mini Project (khác chủ đề với Show-case)
- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Thiết kế và triển khai mã nguồn: **Sử dụng Data Stream Processing thay vì dùng mảng (arrays)** cho các thao tác xử lý tập hợp dữ liệu của người mới bắt đầu.
  - Cấu trúc bài tập lớn/đồ án sẽ tuân theo kiến trúc Monolithic (nguyên khối) thay vì Microservices để bám sát lộ trình đánh giá.

---

## Session 09: Hackathon

---

## Session 10: Giao tiếp bất đồng bộ với WebFlux, Apache Kafka

### Lesson 01 - Giới thiệu về Asynch Service-to-service calls, WebFlux

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Phân tích nghiệp vụ cốt lõi, chuẩn bị cấu trúc code mẫu bằng Spring Boot để sinh viên dễ dàng theo dõi.

### Lesson 02 - Cấu hình WebFlux trong Microservice

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Phân tích nghiệp vụ cốt lõi, chuẩn bị cấu trúc code mẫu bằng Spring Boot để sinh viên dễ dàng theo dõi.

### Lesson 03 - Giới thiệu về Distributed Messaging, Apache Kafka

- _Nội dung gốc:_ -> Gợi ý: Brokers, Topics, Partitions, Producers, Consumers
- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Phân tích nghiệp vụ cốt lõi, chuẩn bị cấu trúc code mẫu bằng Spring Boot để sinh viên dễ dàng theo dõi.

### Lesson 04 - Giới thiệu về Event-driven Architecture

- _Nội dung gốc:_ -> Gợi ý: Ưu điểm kiến trúc hướng sự kiện (Event-driven Architecture) trong việc giảm liên kết lỏng (Loose Coupling) và tăng hiệu năng
- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Phân tích nghiệp vụ cốt lõi, chuẩn bị cấu trúc code mẫu bằng Spring Boot để sinh viên dễ dàng theo dõi.

### Lesson 05 - Cấu hình Apache Kafka trong Microservice

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Phân tích nghiệp vụ cốt lõi, chuẩn bị cấu trúc code mẫu bằng Spring Boot để sinh viên dễ dàng theo dõi.

---

## Session 11: Thực hành giao tiếp bất đồng bộ với WebFlux, Apache Kafka

---

## Session 12: Kháng lỗi hệ thống với Circuit Breaker

### Lesson 01 - Cascading Failure trong Microservice

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Phân tích nghiệp vụ cốt lõi, chuẩn bị cấu trúc code mẫu bằng Spring Boot để sinh viên dễ dàng theo dõi.

### Lesson 02 - Giới thiệu cơ chế Fault Tolerance

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Xử lý lỗi hệ thống và fallback logic với Resilience4j (Circuit Breaker).

### Lesson 03 - Ba trạng thái của Circuit Breaker

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Xử lý lỗi hệ thống và fallback logic với Resilience4j (Circuit Breaker).

### Lesson 04 - Cấu hình Circuit Breaker với Resilience4j

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Xử lý lỗi hệ thống và fallback logic với Resilience4j (Circuit Breaker).

---

## Session 13: Thực hành cấu hình kháng lỗi hệ thống với Circuit Breaker

---

## Session 14: Quản lý giao dịch phân tán với Saga Pattern

### Lesson 01 - Distributed Transactions trong Microservice

- _Nội dung gốc:_ -> Gợi ý: nói về ACID transaction trong Microservice
- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Kiến trúc phân tán (Choreography & Orchestration).
  - Đi sâu vào cơ chế Transaction trong Hibernate: giải thích rõ về Roles, Propagation, và Isolation levels cho sinh viên.

### Lesson 02 - Giới thiệu về Saga Pattern

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Kiến trúc phân tán (Choreography & Orchestration).
  - Đi sâu vào cơ chế Transaction trong Hibernate: giải thích rõ về Roles, Propagation, và Isolation levels cho sinh viên.

### Lesson 03 - Cấu hình Choreography Saga Pattern

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Kiến trúc phân tán (Choreography & Orchestration).
  - Đi sâu vào cơ chế Transaction trong Hibernate: giải thích rõ về Roles, Propagation, và Isolation levels cho sinh viên.

### Lesson 04 - Cấu hình Orchestrator Saga Pattern

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Kiến trúc phân tán (Choreography & Orchestration).
  - Đi sâu vào cơ chế Transaction trong Hibernate: giải thích rõ về Roles, Propagation, và Isolation levels cho sinh viên.

---

## Session 15: Thực hành cấu hình Saga Pattern

---

## Session 16: Tối ưu hiệu năng bằng Spring Cache, Redis

### Lesson 01 - Distributed Caching trong Microservice

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Phân tích nghiệp vụ cốt lõi, chuẩn bị cấu trúc code mẫu bằng Spring Boot để sinh viên dễ dàng theo dõi.

### Lesson 02 - Giới thiệu về Spring Cache kết hợp Redis

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Tối ưu hiệu năng ứng dụng với Spring Cache và Redis. Nắm vững cách áp dụng @Cacheable, @CachePut, @CacheEvict.

### Lesson 03 - Chiến lược Cache-Aside Pattern

- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Tối ưu hiệu năng ứng dụng với Spring Cache và Redis. Nắm vững cách áp dụng @Cacheable, @CachePut, @CacheEvict.

### Lesson 04 - Cấu hình kết nối Redis trong Spring Boot

- _Nội dung gốc:_ -> Gợi ý: Áp dụng các annotation @Cacheable, @CachePut, @CacheEvict
- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Tối ưu hiệu năng ứng dụng với Spring Cache và Redis. Nắm vững cách áp dụng @Cacheable, @CachePut, @CacheEvict.

---

## Session 17: Thực hành tối ưu hiệu năng với Redis Caching

---

## Session 18: Mini Project tổng hợp

### Làm 1 đề kiểm tra 45 phút cho SV làm bài, lấy điểm cá nhân

- _Nội dung gốc:_ Làm 1 SRS cho Mini Project để SV làm bài, trình bày theo nhóm
- _Nội dung gốc:_ Làm 1 đề Mini Project để SV làm bài, trình bày theo nhóm
- _Nội dung gốc:_ Làm 1 link Git Demo cho Mini Project (khác chủ đề với Show-case)
- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Thiết kế và triển khai mã nguồn: **Sử dụng Data Stream Processing thay vì dùng mảng (arrays)** cho các thao tác xử lý tập hợp dữ liệu của người mới bắt đầu.
  - Cấu trúc bài tập lớn/đồ án sẽ tuân theo kiến trúc Monolithic (nguyên khối) thay vì Microservices để bám sát lộ trình đánh giá.

---

## Session 19: Ôn tập cuối môn

### - Ôn tập cuối môn chuẩn bị thi

- _Nội dung gốc:_ - Chốt R-points cho SV lớp học
- **Kiến thức trọng tâm & Định hướng giảng dạy:**
  - Phân tích nghiệp vụ cốt lõi, chuẩn bị cấu trúc code mẫu bằng Spring Boot để sinh viên dễ dàng theo dõi.

---

## Thi thực hành cuối môn

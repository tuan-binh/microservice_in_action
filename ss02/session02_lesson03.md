# Session 02 - Lesson 03: Giới thiệu Microservice Architecture (MSA)

---

## Slide 1: Khi "Ngôi Nhà" Quá Tải: Chuyển Sang Mô Hình "Đô Thị" (Giới thiệu Microservices)

- **Vấn đề thực tế:** Hệ thống Bookstore của bạn giờ đây có lượng người truy cập tăng đột biến ở module Tìm kiếm sách, trong khi module Đặt hàng rất ít khi dùng. Nhưng mỗi lần scale ứng dụng, bạn vẫn phải nhân bản toàn bộ ứng dụng Monolithic khổng lồ lên máy chủ mới, gây lãng phí tài nguyên RAM/CPU cực lớn.
- **Nội dung cốt lõi:** Định nghĩa **Microservice Architecture (MSA) - Kiến trúc vi dịch vụ**. Đây là kiểu kiến trúc phần mềm chia nhỏ ứng dụng thành một tập hợp các dịch vụ nhỏ (services) chạy độc lập trên các tiến trình JVM hoặc các server vật lý hoàn toàn khác nhau. Chúng giao tiếp với nhau thông qua mạng internet (HTTP/REST, gRPC, Message Broker).
- **Code Snippet:** Không có code (Slide khái niệm)
- **Mini-Task:** Thảo luận: Nếu module Đăng nhập trong hệ thống Microservices bị sập, module Tìm kiếm sách có còn hoạt động bình thường được không?
- **Speaker Notes:** "Ở các bài trước, ta đi từ nhà cấp 4 (Monolithic) lên căn nhà nhiều phòng (SOA). Bây giờ, đô thị phát triển, nếu ta nhồi nhét tất cả người dân vào một tòa nhà chung cư khổng lồ thì khi chung cư mất điện, cả đô thị tê liệt. Giải pháp là ta tách các phòng thành các căn nhà độc lập: cửa hàng tiện lợi, nhà thuốc, tiệm sách (Microservices). Mỗi căn nhà tự vận hành độc lập, giao tiếp qua đường sá (mạng internet). Đó chính là Microservices!"
- **Image Prompt:** A minimalist illustration on a white background showing three separate small buildings labeled Book Service, Auth Service, and Order Service, connected by neat roads (lines) with a soft #c00000 glow. Clean vector style.

---

## Slide 2: Cách Nhận Biết Sự Khác Biệt Giữa Các Dịch Vụ

- **Vấn đề thực tế:** Làm thế nào để biết khi nào nên tách một chức năng ra thành một Microservice độc lập?
- **Nội dung cốt lõi:** Các tiêu chí cơ bản để phân rã dịch vụ:
  1. **Ranh giới nghiệp vụ (Business Capability):** Một dịch vụ giải quyết một bài toán nghiệp vụ duy nhất (ví dụ: quản lý sách, xử lý thanh toán).
  2. **Khả năng tự chủ (Autonomy):** Dịch vụ có thể tự triển khai (deploy), tự scale và có cơ sở dữ liệu riêng (Database-per-service).
  3. **Tần suất thay đổi & Scale:** Tách các module cần scale mạnh mẽ (Tìm kiếm) ra khỏi các module ít thay đổi (Báo cáo tài chính).
- **Code Snippet:**
```properties
# book-service/src/main/resources/application.properties
server.port=8081
spring.application.name=book-service

# order-service/src/main/resources/application.properties
server.port=8082
spring.application.name=order-service
```
- **Mini-Task:** Hãy xem xét module "Giỏ hàng" và "Vận chuyển" trong Bookstore. Có nên tách chúng thành 2 microservices độc lập không? Tại sao?
- **Speaker Notes:** "Làm sao để biết khi nào cần tách? Hãy nghĩ đến việc tuyển nhân viên: Nhân viên giao hàng và nhân viên thủ kho có công việc hoàn toàn khác nhau, dùng công cụ khác nhau. Ta tách họ ra để tối ưu hiệu suất. Tương tự, Book Service chạy độc lập ở port 8081, Order Service chạy độc lập ở port 8082. Chúng tự do sinh sống không phụ thuộc vào nhau!"
- **Image Prompt:** A clean minimalist diagram showing two server racks side-by-side on a white background. One glows with a subtle #c00000 outline representing book-service, the other order-service. Clean flat design.

---

## Slide 3: Rào Cản Lớn: Khi Không Còn Giao Tiếp Nội Bộ (Dependency Injection)

- **Vấn đề thực tế:** Ở bài trước (SOA Monolithic), `OrderService` gọi `BookService` cực kỳ dễ dàng qua Dependency Injection `@Autowired`. Bây giờ khi tách thành 2 server riêng biệt (2 file `.jar` chạy ở 2 port khác nhau), làm thế nào để `OrderService` lấy giá sách từ `BookService`?
- **Nội dung cốt lõi:** Trong Microservices, giao tiếp giữa các dịch vụ không còn là gọi hàm trong RAM (in-memory calls), mà phải qua giao tiếp mạng (**Network Calls - HTTP REST/gRPC**). Điều này dẫn đến độ trễ mạng (latency) và các rủi ro mất kết nối mạng.
- **Code Snippet:**
```java
// Ở Monolithic SOA: Gọi trực tiếp qua bộ nhớ RAM (Dependency Injection)
double price = bookService.getBookPrice(bookId); 

// Ở Microservices: Gọi qua mạng thông qua HTTP REST API (giả lập RestTemplate, không dùng mảng)
String url = "http://localhost:8081/books/" + bookId + "/price";
Double price = restTemplate.getForObject(url, Double.class); 
```
- **Mini-Task:** Trả lời: Nếu máy chủ của `book-service` đột ngột bị sập, điều gì sẽ xảy ra với hàm tính tiền của `order-service` khi nó gọi qua mạng?
- **Speaker Notes:** "Hãy tưởng tượng bạn ở nhà (Monolithic), muốn hỏi người thân món này bao nhiêu tiền thì chỉ cần nói một câu (Dependency Injection). Nhưng khi người thân dọn ra ở riêng căn nhà khác (Microservices), bạn phải nhấc điện thoại lên gọi (HTTP Call). Cuộc gọi này có thể bị nghẽn mạng, bị cúp máy giữa chừng. Đó chính là rào cản cực lớn của Microservices mà chúng ta phải học cách xử lý ở các session sau!"
- **Image Prompt:** A minimalist diagram on a white background showing two remote nodes trying to communicate over a dotted line (network). A red #c00000 lightning bolt icon represents network lag/failure. Clean vector.

---

## Slide 4: Nguyên Tắc Bất Di Dịch: Database-Per-Service

- **Vấn đề thực tế:** Trong Monolithic, mọi module dùng chung một Database. Nếu module Order muốn lấy thông tin sách, chỉ cần viết một câu lệnh SQL `JOIN` bảng `books` và bảng `orders`. Nhưng trong Microservices, chuyện gì xảy ra nếu dùng chung một database?
- **Nội dung cốt lõi:** Nguyên tắc **Database-per-service**: Mỗi Microservice sở hữu riêng cơ sở dữ liệu của nó. Các dịch vụ khác tuyệt đối không được truy cập trực tiếp vào DB của dịch vụ khác. Muốn lấy dữ liệu, bắt buộc phải gọi qua API của dịch vụ sở hữu. Không được phép dùng SQL `JOIN` liên dịch vụ.
- **Code Snippet:**
```java
import java.util.List;
import java.util.stream.Collectors;

// Record đại diện cho Book nhận từ API bên ngoài (Không dùng mảng)
public record BookDto(Long id, String title, double price, boolean isBestSeller) {}

public class BestSellerService {
    // Lọc sách bán chạy sử dụng Stream API thay thế SQL JOIN liên DB
    public List<BookDto> filterBestSellers(List<BookDto> booksFromApi) {
        return booksFromApi.stream()
                .filter(BookDto::isBestSeller)
                .collect(Collectors.toList());
    }
}
```
- **Mini-Task:** Thảo luận: Tại sao việc dùng chung một database trong Microservices lại phá hỏng tính tự chủ (autonomy) của các dịch vụ?
- **Speaker Notes:** "Trong Monolithic, ta dùng chung 1 két sắt (Database). Ai cũng có chìa khóa để lấy tiền. Nhưng trong Microservices, mỗi người tự giữ một ví tiền riêng. Thủ kho không được tự tiện sang ví của kế toán lấy tiền. Nếu thủ kho muốn tiền, phải hỏi kế toán và kế toán đưa cho. Điều này giúp bảo mật dữ liệu và khi thay đổi cấu trúc ví của thủ kho, kế toán không bị ảnh hưởng."
- **Image Prompt:** A minimalist graphic on a white background showing two separate cylinder icons (databases) side by side, connected to their respective services with red #c00000 accent colors. No cross-connections between databases.

---

## Slide 5: Lộ Trình Đồ Án & Thực Tế Sư Phạm

- **Vấn đề thực tế:** Microservices tuyệt vời như vậy, tại sao đồ án thực hành của chúng ta vẫn được hướng dẫn viết theo kiến trúc Monolithic (SOA)?
- **Nội dung cốt lõi:** Định hướng học tập thực tế cho sinh viên:
  1. **Độ phức tạp vận hành:** Microservices đòi hỏi kiến thức vận hành cực lớn (Docker, Kubernetes, Gateway, Centralized Config, Tracing...).
  2. **Định hướng giáo trình:** Để đảm bảo đánh giá chính xác năng lực cốt lõi (Spring MVC, Database JPA, Stream API) mà không bị phân tâm bởi hạ tầng phức tạp, cấu trúc đồ án tốt nghiệp/bài tập lớn của sinh viên vẫn hướng về **Monolithic (SOA)**.
  3. Việc học Microservices giúp sinh viên có tư duy hệ thống lớn để đi làm, còn đồ án Monolithic là bài thực hành kỹ năng code thực tế vững chắc nhất.
- **Code Snippet:** Không có code (Slide định hướng giáo trình)
- **Mini-Task:** Hãy tự đánh giá xem hệ thống của đồ án nhóm bạn đã đủ lớn đến mức cần Microservices chưa, hay Monolithic SOA đã là quá tốt?
- **Speaker Notes:** "Học Microservices là để các bạn có tư duy thiết kế hệ thống lớn khi đi làm ở các tập đoàn. Nhưng trong đồ án môn học, việc cố đấm ăn xôi triển khai Microservices khi chưa vững code Spring MVC cơ bản giống như chưa biết đi đã đòi học chạy. Nó sẽ khiến các bạn mất rất nhiều thời gian debug mạng thay vì tập trung vào logic nghiệp vụ. Hãy xây dựng một Monolithic SOA thật sạch sẽ, đó mới là điểm cộng lớn nhất!"
- **Image Prompt:** A minimalist balance scale on a white background. One side has a block labeled "Monolithic Project (Solid & Clean)" and the other has multiple tiny blocks labeled "Microservices (Complex Dev-Ops)". The scale is balanced with a soft #c00000 glow.

---

## Slide 6: Tổng Kết & Hành Trình Phía Trước

- **Vấn đề thực tế:** Đóng gói kiến thức Session 02 để sẵn sàng bước vào thế giới Spring Cloud của Session 03.
- **Nội dung cốt lõi:**
  1. Microservices chia nhỏ ứng dụng thành các dịch vụ độc lập chạy ở các server khác nhau.
  2. Giao tiếp chuyển từ gọi hàm nội bộ (DI) sang gọi qua mạng (HTTP REST).
  3. Nguyên tắc Database-per-service đảm bảo tính độc lập.
  4. Đồ án môn học vẫn tập trung xây dựng Monolithic SOA vững chắc.
- **Code Snippet:** Không có code.
- **Mini-Task:** Viết một đoạn văn ngắn (5-7 câu) so sánh sự khác biệt lớn nhất giữa SOA và Microservices theo cách hiểu của bạn.
- **Speaker Notes:** "Vậy là chúng ta đã kết thúc Session 02 với hành trình từ Monolithic truyền thống phân tầng, qua Monolithic SOA quy hoạch theo nghiệp vụ, đến Microservice phân rã hoàn toàn. Bắt đầu từ Session 03 tuần sau, chúng ta sẽ bắt tay vào tìm hiểu công nghệ Spring Cloud để xem làm cách nào để các Microservices này có thể tự tìm thấy nhau và quản lý cấu hình tập trung nhé. Cảm ơn các bạn!"
- **Image Prompt:** A minimalist vector path on a white background with three main station pins: "Monolithic", "SOA", and "Microservices" highlighted in solid red #c00000. An arrow points to the next upcoming phase "Spring Cloud".

# Session 02 - Lesson 01: Giới thiệu Kiến trúc Nguyên khối (Monolithic Architecture)

---

## Slide 1: Khởi Đầu Của Mọi Dự Án

- **Vấn đề thực tế:** Khi làm bài tập lớn đầu đời bằng Spring Boot (ví dụ: làm trang web bán sách), các bạn thường tạo một dự án duy nhất, viết toàn bộ code đăng ký tài khoản, xem danh sách sách, giỏ hàng, thanh toán vào đó và chạy ứng dụng chỉ bằng một lần bấm nút Run.
- **Nội dung cốt lõi:** Đó chính là **Kiến trúc Nguyên khối (Monolithic Architecture)**. Toàn bộ các module chức năng (giao diện, logic nghiệp vụ, kết nối dữ liệu) được đóng gói chung thành một khối chạy duy nhất (thường là 1 file `.jar` hoặc `.war`) và chạy chung trên một tiến trình JVM, một máy chủ.
- **Code Snippet:** Không có code (Slide khái niệm)
- **Mini-Task:** Hãy kiểm tra lại dự án Java Web cũ của bạn. Có phải toàn bộ mã nguồn của bạn được compile ra một file `.jar` duy nhất để chạy không?
- **Speaker Notes:** "Chào các bạn! Hôm nay chúng ta bắt đầu bài học đầu tiên về kiến trúc phần mềm: Monolithic Architecture. Đừng lo lắng về cái tên nghe có vẻ học thuật. Hãy nhớ lại môn học trước, các bạn tạo một project Spring Boot, viết tất cả Controller, Service, Entity vào đó rồi chạy. Đó chính là Monolithic! Nó giống như một ngôi nhà cấp 4 vậy: ăn, ngủ, tiếp khách đều chung một phòng. Mọi thứ rất gọn gàng và tiện lợi khi chỉ có một vài người ở."
- **Image Prompt:** A minimalist vector illustration on a white background showing a single large solid concrete house representing a Monolithic app, housing symbols for User, Book Store, and Cart inside. Standard text colors, with a soft #c00000 glow surrounding the house. Clean and modern.

---

## Slide 2: Tại Sao Monolithic Lại Là "Chân Ái" Ban Đầu?

- **Vấn đề thực tế:** Khi bắt đầu mở một dự án khởi nghiệp hoặc làm đồ án môn học, tại sao chúng ta không dùng ngay các kiến trúc phức tạp như Microservices để "khoe" công nghệ?
- **Nội dung cốt lõi:** Lợi thế vượt trội của Monolithic ở giai đoạn đầu:
  1. **Dễ phát triển (Easy Development):** Chỉ cần mở một IDE, code chạy tập trung, không cần cấu hình mạng phức tạp.
  2. **Dễ kiểm thử (Easy Testing):** Chạy thử ứng dụng cực kỳ đơn giản, chỉ cần click Run trên IDE hoặc kiểm thử tích hợp (Integration Test) cục bộ.
  3. **Dễ triển khai (Easy Deployment):** Đóng gói thành một file `.jar` duy nhất rồi upload lên máy chủ là xong.
- **Code Snippet:**

```java
// Cấu trúc package Monolithic phân tách theo tầng truyền thống (Layer-based structure)
src/main/java/com/bookstore
 ├── controller/   // Gom chung tất cả Controller (AuthController, BookController...)
 ├── service/      // Gom chung tất cả Service (AuthService, BookService...)
 ├── repository/   // Gom chung tất cả Repository (BookRepository, UserRepository...)
 ├── model/        // Gom chung tất cả Entity/Model (Book, User...)
 └── BookstoreApplication.java // Chạy toàn bộ ứng dụng
```

- **Mini-Task:** Hãy suy nghĩ và trả lời: Nếu bạn muốn chạy thử dự án Monolithic, bạn cần chạy bao nhiêu câu lệnh trên terminal?
- **Speaker Notes:** "Hãy nhớ rằng, Monolithic không hề lỗi thời! 99% các dự án lớn như Facebook hay Netflix đều bắt đầu từ Monolithic. Giống như khi bạn mới mở một quán trà sữa nhỏ, một mình bạn vừa làm thu ngân, pha chế, dọn dẹp (Monolithic) là tối ưu nhất. Không ai rảnh rỗi đi thuê 3 người cho 3 bộ phận khi một ngày chỉ bán được 5 ly trà sữa cả. Monolithic giúp đưa sản phẩm ra thị trường nhanh nhất với chi phí rẻ nhất."
- **Image Prompt:** A clean flat vector diagram on a transparent background showing three neat folder icons (labeled Auth, Book, Order) being packed together into a single shipping box. The box has a subtle #c00000 outline.

---

## Slide 3: Cấu Trúc Phân Lớp Spring MVC Chuẩn Trong Monolithic

- **Vấn đề thực tế:** Làm thế nào để code của dự án Monolithic không biến thành "nồi lẩu thập cẩm" (spaghetti code) khi có thêm nhiều tính năng mới?
- **Nội dung cốt lõi:** Tổ chức mã nguồn theo mô hình **Spring MVC chuẩn (Controller - Service - Repository)**:
  1. **Controller:** Tiếp nhận yêu cầu HTTP từ client, điều phối dữ liệu.
  2. **Service:** Xử lý logic nghiệp vụ chính (Business Logic).
  3. **Repository (DAO):** Tương tác với cơ sở dữ liệu.
     Việc phân chia lớp rõ ràng giúp code có tính module hóa cao, dễ bảo trì và tái sử dụng bên trong khối ứng dụng.
- **Code Snippet:**

```java
import org.springframework.web.bind.annotation.*;
import org.springframework.stereotype.*;
import java.util.List;
import java.util.stream.Collectors;

// Record đại diện cho dữ liệu Book (Không dùng mảng)
public record Book(Long id, String title, double price, boolean active) {}

@RestController
@RequestMapping("/books")
class BookController {
    private final BookService bookService;
    public BookController(BookService bookService) { this.bookService = bookService; }

    @GetMapping("/active")
    public List<Book> getActiveBooks() { return bookService.getActiveBooks(); }
}

@Service
class BookService {
    private final BookRepository bookRepository;
    public BookService(BookRepository bookRepository) { this.bookRepository = bookRepository; }

    public List<Book> getActiveBooks() {
        return bookRepository.findAll().stream()
                .filter(Book::active)
                .collect(Collectors.toList());
    }
}

@Repository
class BookRepository {
    public List<Book> findAll() {
        return List.of(
            new Book(1L, "Java Design Patterns", 150000, true),
            new Book(2L, "Spring Boot Microservices", 250000, false),
            new Book(3L, "Data Stream Processing", 180000, true)
        );
    }
}
```

- **Mini-Task:** Hãy xác định luồng đi của dữ liệu từ khi Client gọi `GET /books/active` cho đến khi nhận được kết quả.
- **Speaker Notes:** "Để giữ cho ngôi nhà Monolithic của chúng ta ngăn nắp, chúng ta sử dụng Spring MVC. Nó giống như quy trình trong một nhà hàng sang trọng: Khách hàng yêu cầu món ăn với bồi bàn (Controller). Bồi bàn chuyển yêu cầu cho đầu bếp chính xử lý công thức nấu (Service). Đầu bếp chính yêu cầu thủ kho xuất nguyên liệu (Repository). Mỗi người một việc, phối hợp nhịp nhàng trong cùng một tòa nhà!"
- **Image Prompt:** A minimalist architectural flow chart on a white background. Three vertical pillars labeled Controller, Service, and Repository. Thin connecting arrows highlight the data flow direction, colored in red #c00000. Clean design.

---

## Slide 4: Xử Lý Dữ Liệu Thực Chiến: Stream API Thay Thế Vòng Lặp

- **Vấn đề thực tế:** Khi lấy danh sách từ Repository, nếu cần lọc sách theo giá hoặc trạng thái, dùng vòng lặp `for` truyền thống khiến code dài dòng, dễ xảy ra lỗi logic và khó đọc.
- **Nội dung cốt lõi:** Quy tắc bắt buộc: **Tuyệt đối không sử dụng mảng (arrays)**. Mọi thao tác lọc, chuyển đổi tập dữ liệu phải sử dụng **Java Stream API**.
  - `stream()`: Chuyển collection thành dòng dữ liệu.
  - `filter()`: Lọc các phần tử theo điều kiện.
  - `map()`: Biến đổi kiểu dữ liệu.
  - `collect()`: Thu gom kết quả về List/Set.
- **Code Snippet:**

```java
import org.springframework.stereotype.Service;
import java.util.List;
import java.util.stream.Collectors;

@Service
public class BookService {
    private final BookRepository bookRepository;
    public BookService(BookRepository bookRepository) { this.bookRepository = bookRepository; }

    // Tìm các sách có giá dưới mức tối đa và đang kích hoạt sử dụng Stream API
    public List<Book> getAffordableBooks(double maxPrice) {
        return bookRepository.findAll().stream()
                .filter(Book::active)
                .filter(b -> b.price() <= maxPrice)
                .collect(Collectors.toList());
    }
}
```

- **Mini-Task:** Viết thêm một hàm `getBookNames()` trả về danh sách tên sách (`List<String>`) đang kích hoạt sử dụng Stream `map()`.
- **Speaker Notes:** "Hãy từ bỏ hoàn toàn thói quen dùng vòng lặp for và mảng trong Java. Tại sao? Vì dùng Java Stream API giúp mã nguồn của các bạn trông thanh lịch, dễ đọc hơn và hạn chế tối đa các lỗi vặt như NullPointerException hay ArrayIndexOutOfBoundsException. Code chạy mượt mà như một dòng suối tự nhiên!"
- **Image Prompt:** A high-end minimalist graphic on a white background showing mixed colored geometric shapes entering a funnel and exiting as a uniform stream of red #c00000 circles. Clean lines, vector style.

---

## Slide 5: Nỗi Đau Quá Tải & Giới Hạn Của Monolithic

- **Vấn đề thực tế:** Khi dự án của bạn phát triển từ 10.000 dòng code lên 1.000.000 dòng code với 50 dev cùng làm việc, điều gì sẽ xảy ra nếu module Đăng nhập bị lỗi cạn kiệt bộ nhớ (OutOfMemoryError)?
- **Nội dung cốt lõi:** Những giới hạn chí mạng của Monolithic khi hệ thống phình to:
  1. **Độ phụ thuộc cao (Tight Coupling):** Một lỗi nhỏ ở một module có thể làm sập toàn bộ ứng dụng (kéo sập cả hệ thống thanh toán).
  2. **Khó mở rộng (Scaling):** Không thể scale riêng lẻ. Nếu module tìm kiếm sách cần nhiều CPU để xử lý, ta bắt buộc phải nhân bản cả cục Monolithic khổng lồ lên server mới, gây lãng phí RAM/CPU cực lớn.
  3. **Xung đột khi merge code:** Nhiều nhóm cùng làm việc trên một source code chung gây conflict liên tục.
- **Code Snippet:** Không có code (Slide phân tích kiến trúc)
- **Mini-Task:** Hãy thảo luận: Nếu bạn muốn nâng cấp phiên bản Spring Boot của riêng module "Giỏ hàng" lên bản mới nhất trong khi các module khác chưa sẵn sàng, bạn có làm được trong Monolithic không?
- **Speaker Notes:** "Ngôi nhà cấp 4 ban đầu rất ấm cúng. Nhưng khi có 100 người vào ở, nó trở thành thảm họa. Chỉ cần nhà vệ sinh bị tắc (module Auth bị lỗi), cả ngôi nhà không thể sinh hoạt được nữa (toàn bộ ứng dụng sập). Ngoài ra, nếu chỉ có một người cần phòng làm việc rộng hơn (module Book cần nhiều CPU), ta lại phải xây thêm một ngôi nhà cấp 4 y hệt bên cạnh. Đó là lúc ta phải tìm cách phân rã hệ thống."
- **Image Prompt:** A minimalist illustration of a single large solid grey block showing fracture cracks running through it. One small area on the block contains a glowing red #c00000 warning sign. Clean white background.

---

## Slide 6: Tổng Kết

- **Vấn đề thực tế:** Nhận thức rõ vị trí của Monolithic để chuẩn bị cho các bài học kiến trúc tiếp theo.
- **Nội dung cốt lõi:**
  1. Monolithic là điểm khởi đầu lý tưởng cho hầu hết dự án nhỏ và vừa.
  2. Tổ chức code Spring MVC chuẩn giúp kéo dài tuổi thọ của dự án Monolithic.
  3. Khi hệ thống quá lớn, Monolithic bộc lộ điểm yếu về độ tin cậy và khả năng scale. Đây là động lực dẫn đến sự ra đời của **SOA** (Session 02 - Lesson 02) và **Microservices** (Session 02 - Lesson 03).
- **Code Snippet:** Không có code.
- **Mini-Task:** Hãy phác thảo sơ đồ liên kết giữa các package trong đồ án hiện tại của bạn để xem mức độ phụ thuộc (coupling) giữa chúng.
- **Speaker Notes:** "Hôm nay chúng ta đã hiểu sâu về kiến trúc Monolithic: cả điểm tốt lẫn điểm chưa tốt của nó. Đừng ghét bỏ nó, hãy tôn trọng nó vì nó nuôi sống hầu hết các doanh nghiệp khởi nghiệp. Bài học tiếp theo, chúng ta sẽ bắt đầu tìm cách 'quy hoạch' lại Monolithic bằng cách chia nhỏ logic nghiệp vụ thông qua kiến trúc SOA (Service-Oriented Architecture). Cảm ơn các bạn!"
- **Image Prompt:** A minimalist timeline roadmap on a white background showing a path. The first node "Monolithic" is highlighted with a solid red #c00000 circle, with dotted lines leading to "SOA" and "Microservices" nodes. Clean vector.

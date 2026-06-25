# Session 02 - Lesson 02: Giới thiệu Service-Oriented Architecture (SOA)

---

## Slide 1: Bước Tiến Hóa Từ Monolithic: Tại Sao Phải Quy Hoạch Lại?

- **Vấn đề thực tế:** Khi dự án Bookstore của bạn phình to từ 3 file code lên 300 file code, tất cả Controller của Auth, Book, Order đều nằm lẫn lộn trong thư mục `controller/`. Khi một lập trình viên sửa code cho module Book, họ vô tình sửa nhầm hoặc gây ảnh hưởng đến logic của Auth do các thành phần đan xen quá chặt chẽ.
- **Nội dung cốt lõi:** Khái niệm **Service-Oriented Architecture (SOA) - Kiến trúc hướng dịch vụ**. Đây là tư duy chia ứng dụng thành các dịch vụ logic (Logical Services) độc lập và có thể tái sử dụng. Lúc này, chúng ta chưa tách server (vẫn chạy chung một ứng dụng Monolithic), mà tập trung quy hoạch cấu trúc code bên trong dự án cho gọn gàng.
- **Code Snippet:** Không có code (Slide khái niệm)
- **Mini-Task:** Hãy kể tên những khó khăn khi bạn muốn copy toàn bộ code của module Book sang một dự án khác nếu code đang nằm rải rác ở `controller/`, `service/`, `repository/`.
- **Speaker Notes:** "Ở bài trước, ta ví Monolithic như ngôi nhà cấp 4. Khi đông người (nhiều tính năng), nếu ai cũng sinh hoạt chung một phòng thì rất hỗn loạn. Do đó, ta phải phân chia ngôi nhà thành các khu vực chức năng riêng: Phòng khách để tiếp khách, phòng bếp để nấu ăn, phòng ngủ để nghỉ ngơi. Mỗi phòng là một 'Service'. Chúng ta vẫn ở chung một ngôi nhà (chung server), chỉ là quy hoạch lại không gian cho gọn gàng thôi. Đó chính là SOA ở mức độ logic!"
- **Image Prompt:** A minimalist illustration on a white background showing a single house layout split into neat, distinct rooms labeled Auth, Book, and Order. A soft #c00000 glow outlines the room borders. Clean design.

---

## Slide 2: Phân Tách Nghiệp Vụ Cột Lõi (Logical Separation)

- **Vấn đề thực tế:** Làm thế nào để phân chia ranh giới (boundaries) cho ngôi nhà Bookstore gọn gàng nhất?
- **Nội dung cốt lõi:** Định hình ranh giới nghiệp vụ (Business Boundaries). Thay vì chia theo TẦNG (Layer-based), ta chia dự án Bookstore theo NGHIỆP VỤ (Feature-based package structure). Mỗi nghiệp vụ sẽ tự quản lý Controller, Service, Repository riêng của mình.
- **Code Snippet:**
```java
// TRƯỚC (Layer-based - Lesson 01)        // SAU (Feature-based/SOA - Lesson 02)
src/main/java/com/bookstore              src/main/java/com/bookstore
 ├── controller/                          ├── book/
 │    ├── BookController.java             │    ├── BookController.java
 │    └── OrderController.java            │    ├── BookService.java
 ├── service/                             │    └── BookRepository.java
 │    ├── BookService.java                ├── order/
 │    └── OrderService.java               │    ├── OrderController.java
 └── ...                                  │    ├── OrderService.java
                                          │    └── OrderRepository.java
                                          └── ...
```
- **Mini-Task:** Hãy vẽ hoặc mô phỏng lại cấu trúc package này trong dự án Spring Boot của bạn.
- **Speaker Notes:** "Hãy nhìn sự khác biệt! Thay vì gom hết quần áo, giày dép, sách vở vào chung một tủ lớn (Layer-based), chúng ta phân chia thành tủ quần áo riêng, tủ giày riêng (Feature-based). Cách chia này giúp mỗi lập trình viên có thể làm việc độc lập trên module của mình mà không sợ đụng chạm vào code của người khác."
- **Image Prompt:** A clean, flat vector diagram comparing two folders on a white background: one titled "Layer-based" containing mixed items, and one titled "Feature-based" split into three clean colored folders (Auth, Book, Order) with #c00000 outlines.

---

## Slide 3: Hiện Thực Hóa Logical Service với Stream API

- **Vấn đề thực tế:** Trong module `book`, làm sao để cung cấp dịch vụ lấy danh sách sách còn hàng cho các module khác sử dụng mà không làm lộ cấu trúc dữ liệu bên trong?
- **Nội dung cốt lõi:** Xây dựng `BookService` như một logical service độc lập, cung cấp API nội bộ thông qua việc đóng gói logic xử lý dữ liệu bằng Stream API (không dùng mảng).
- **Code Snippet:**
```java
package com.bookstore.book;

import org.springframework.stereotype.Service;
import java.util.List;
import java.util.stream.Collectors;

// Record đại diện cho dữ liệu Book (Đồng bộ với Lesson 01, không dùng mảng)
public record Book(Long id, String title, double price, boolean active) {}

@Service
public class BookService {
    private final BookRepository bookRepository;
    public BookService(BookRepository bookRepository) { this.bookRepository = bookRepository; }

    // Cung cấp dịch vụ lấy các sách đang mở bán (Active)
    public List<Book> getActiveBooks() {
        return bookRepository.findAll().stream()
                .filter(Book::active)
                .collect(Collectors.toList());
    }
}
```
- **Mini-Task:** Viết thêm phương thức `getBookById(Long id)` trong `BookService` sử dụng Stream `filter()` và `findFirst()`.
- **Speaker Notes:** "Trong SOA, mỗi service hoạt động độc lập và chỉ cung cấp các dịch vụ cần thiết ra bên ngoài. Ở đây, `BookService` đóng vai trò là nhà cung cấp dịch vụ sách. Khi bất kỳ module nào cần thông tin về sách, họ chỉ cần gọi đến service này mà không cần quan tâm Repository lấy dữ liệu từ đâu hay lọc như thế nào."
- **Image Prompt:** A minimalist icon representing a service provider, showing a book folder connected to a clean output pipe with a soft #c00000 glow on a white background.

---

## Slide 4: Giao Tiếp Giữa Các Logical Services (Dependency Injection)

- **Vấn đề thực tế:** Khi khách hàng đặt hàng, module `order` cần gọi module `book` để tính toán tổng tiền đơn hàng. Trong một ứng dụng Monolithic, chúng giao tiếp với nhau như thế nào?
- **Nội dung cốt lõi:** Vì các dịch vụ này vẫn chạy chung trên một JVM (chưa tách server vật lý), việc giao tiếp được thực hiện thông qua **Dependency Injection** (Constructor Injection). `OrderService` sẽ yêu cầu Spring inject `BookService` để gọi các phương thức dịch vụ.
- **Code Snippet:**
```java
package com.bookstore.order;

import com.bookstore.book.Book;
import com.bookstore.book.BookService;
import org.springframework.stereotype.Service;
import java.util.List;

@Service
public class OrderService {
    private final BookService bookService; // Inject Service từ module book

    // Constructor Injection
    public OrderService(BookService bookService) {
        this.bookService = bookService;
    }

    // Tính tổng tiền đơn hàng dựa trên danh sách ID sách khách mua (Không dùng mảng)
    public double calculateTotalAmount(List<Long> bookIds) {
        List<Book> activeBooks = bookService.getActiveBooks();
        return activeBooks.stream()
                .filter(b -> bookIds.contains(b.id()))
                .mapToDouble(Book::price)
                .sum();
    }
}
```
- **Mini-Task:** Hãy giải thích tại sao không nên inject `BookRepository` trực tiếp vào `OrderService`.
- **Speaker Notes:** "Khi các phòng trong nhà làm việc với nhau, ví dụ bạn ở phòng khách muốn ăn cơm, bạn sẽ gọi đầu bếp ở phòng bếp (gọi `BookService`), chứ bạn không tự tiện đi vào nhà kho lục lọi nguyên liệu (`BookRepository`). Việc gọi qua Service giúp giữ vững ranh giới nghiệp vụ và đảm bảo tính bảo mật, đóng gói dữ liệu của từng phòng!"
- **Image Prompt:** Two minimalist puzzle pieces fitting together perfectly on a white background, one labeled 'Order Service' and the other 'Book Service'. The interlocking connection line glows in #c00000.

---

## Slide 5: So Sánh Đối Chiếu: Monolithic Phân Tầng vs Monolithic SOA

- **Vấn đề thực tế:** Làm thế nào để phân biệt rõ ràng hai kiến trúc này khi cả hai đều chạy chung một file `.jar` duy nhất?
- **Nội dung cốt lõi:** Bảng so sánh các tiêu chí cốt lõi:
  | Tiêu chí | Monolithic Phân Tầng (Layer-based) | Monolithic SOA (Feature-based) |
  | :--- | :--- | :--- |
  | **Cách tổ chức code** | Gom theo công nghệ (Controller, Service, Repository) | Gom theo nghiệp vụ (Auth, Book, Order) |
  | **Độ phụ thuộc (Coupling)** | Rất cao, các tính năng đan xen phức tạp | Thấp hơn, ranh giới rõ ràng qua các Service Interface |
  | **Khả năng tách nhỏ** | Cực kỳ khó khăn, phải bóc tách toàn bộ dự án | Rất dễ dàng, chỉ cần bê nguyên package nghiệp vụ ra |
- **Code Snippet:** Không có code (Slide bảng so sánh)
- **Mini-Task:** Dựa vào bảng so sánh, hãy thảo luận xem kiến trúc nào sẽ giúp team của bạn (gồm nhiều dev) làm việc dễ dàng hơn.
- **Speaker Notes:** "Hãy nhớ, cả hai đều là Monolithic vì chúng chạy trên một server duy nhất. Điểm khác biệt lớn nhất nằm ở **tư duy tổ chức code**. Monolithic SOA chính là bước đệm cực kỳ quan trọng giúp chúng ta chuẩn bị cho hành trình tiến lên Microservices ở các bài học tiếp theo!"
- **Image Prompt:** A clean vertical split comparison layout on a white background. Left side: a large chaotic block (Layer-based). Right side: three neatly aligned blocks (SOA) with a prominent red #c00000 checkmark.

---

## Slide 6: Tổng Kết

- **Vấn đề thực tế:** Đóng gói kiến thức SOA để sẵn sàng nâng cấp lên Microservices.
- **Nội dung cốt lõi:**
  1. SOA là kiến trúc hướng dịch vụ, giúp chia nhỏ logic nghiệp vụ để dễ quản lý.
  2. Trong Monolithic, SOA được hiện thực hóa qua cấu trúc package theo tính năng (Feature-based) và gọi nhau qua Dependency Injection.
  3. Luôn đảm bảo không dùng mảng, tận dụng Java Stream API để giữ code sạch sẽ và an toàn.
- **Code Snippet:** Không có code.
- **Mini-Task:** Viết một API Controller `/orders/total` nhận vào danh sách ID sách và trả về tổng tiền đơn hàng.
- **Speaker Notes:** "Hôm nay chúng ta đã học cách quy hoạch lại ngôi nhà Monolithic thành các phòng ban ngăn nắp bằng kiến trúc SOA logic. Đây là bước chuẩn bị vô cùng quan trọng. Bài học sau, chúng ta sẽ bắt đầu tìm hiểu xem, nếu ngôi nhà này quá tải và chúng ta phải tách hẳn các phòng thành các căn nhà độc lập chạy trên các server khác nhau (Microservices), thì chúng ta sẽ phải giải quyết những bài toán gì nhé!"
- **Image Prompt:** A minimalist road map on a white background. The node "SOA" is highlighted in red #c00000, with a clear arrow pointing forward to the next node labeled "Microservices".

# Session 02 - Lesson 04: Thiết kế Database cho dự án Microservice

---

## Slide 1: Nỗi Đau Dùng Chung Cơ Sở Dữ Liệu (Monolithic Database Pain Points)

- **Vấn đề thực tế:** Trong hệ thống Bookstore Monolithic trước đây, module Book và module Order dùng chung 1 cơ sở dữ liệu MySQL. Khi module Book thực hiện thay đổi cấu trúc bảng `books` (ví dụ: đổi tên cột `title` thành `name`), code của module Order lập tức bị lỗi biên dịch vì câu lệnh SQL `JOIN` của nó bị hỏng.
- **Nội dung cốt lõi:** Tư duy **Database-per-service** trong Microservices. Mỗi dịch vụ sở hữu và quản lý một cơ sở dữ liệu riêng của nó (ví dụ: `bookdb` và `orderdb`). Các dịch vụ hoàn toàn độc lập về mặt lưu trữ, việc thay đổi cấu trúc dữ liệu của một bảng không làm ảnh hưởng trực tiếp đến dịch vụ khác.
- **Code Snippet:** Không có code (Slide khái niệm)
- **Mini-Task:** Thảo luận: Nếu module Order cần thông tin sách nhưng DB đã bị tách riêng, làm sao để lấy được thông tin đó mà không được phép `JOIN` trực tiếp trong Database?
- **Speaker Notes:** "Trong Monolithic, tất cả các phòng dùng chung một cái két sắt lớn. Chỉ cần một người đổi ổ khóa hay làm mất chìa khóa, cả nhà không lấy được tiền. Với Database-per-service, mỗi phòng tự có một két sắt nhỏ riêng. Người phòng khách muốn tiền của phòng bếp thì phải gõ cửa hỏi đầu bếp, đầu bếp tự mở két của mình lấy ra đưa cho. Sự độc lập này giúp hệ thống cực kỳ an toàn và dễ thay đổi."
- **Image Prompt:** A minimalist illustration on a white background showing a single large database cylinder connected to multiple services, contrasted with two separate database cylinders connected to their respective services with a soft #c00000 glow. Clean vector style.

---

## Slide 2: Thiết Kế Database & Mapping Entity Với JPA/Hibernate

- **Vấn đề thực tế:** Làm thế nào để ánh xạ (map) các bảng vật lý trong cơ sở dữ liệu thành các đối tượng Java (Entity) một cách chuẩn chỉ trong Spring Boot?
- **Nội dung cốt lõi:** Sử dụng JPA (Java Persistence API) và Hibernate để map Entity. Giải thích cách ánh xạ bảng và các trường, cách sử dụng các annotation cơ bản như `@Entity`, `@Table`, `@Id`, `@GeneratedValue`, `@Column`.
- **Code Snippet:**

```java
package com.bookstore.book.model;

import javax.persistence.*;

@Entity
@Table(name = "books")
public class Book {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String title;

    @Column(nullable = false)
    private double price;

    private boolean active;

    // Constructors (Không dùng mảng)
    public Book() {}
    public Book(Long id, String title, double price, boolean active) {
        this.id = id;
        this.title = title;
        this.price = price;
        this.active = active;
    }

    // Getters and Setters
    public Long getId() { return id; }
    public String getTitle() { return title; }
    public double getPrice() { return price; }
    public boolean isActive() { return active; }
}
```

- **Mini-Task:** Hãy tạo class Entity `Order` trong `order-service` với các trường tương ứng dựa theo cấu trúc trên.
- **Speaker Notes:** "Entity chính là chiếc gương phản chiếu cấu trúc bảng trong Database của bạn vào thế giới Java. Thay vì viết những câu lệnh SQL dài dòng để insert hay select, Hibernate giúp chúng ta thao tác trực tiếp trên đối tượng Book. Hãy chú ý đặt tên bảng và trường khớp với DB để tránh lỗi mapping nhé!"
- **Image Prompt:** A minimalist icon showing a database table symbol on the left pointing via a thin red #c00000 arrow to a Java class symbol on the right. White background.

---

## Slide 3: Bài Toán Tìm Kiếm Động (Dynamic Query Problem)

- **Vấn đề thực tế:** Khách hàng muốn tìm kiếm sách trong kho. Tuy nhiên, họ có thể chỉ tìm theo tên, hoặc chỉ tìm theo giá tối đa, hoặc tìm theo cả hai điều kiện cùng lúc. Nếu dùng các hàm Repository tĩnh thông thường, chúng ta sẽ phải viết rất nhiều hàm `findBy...And...` khác nhau cho từng tổ hợp điều kiện, dẫn đến code phình to rất nhanh.
- **Nội dung cốt lõi:** Khái niệm **Dynamic Query** (Truy vấn động). Giải pháp trong Spring Data JPA là sử dụng **JPA Specifications** dựa trên Criteria API để xây dựng các điều kiện truy vấn động một cách linh hoạt, tái sử dụng được và tránh được việc viết SQL thủ công.
- **Code Snippet:**

```java
package com.bookstore.book.repository;

import com.bookstore.book.model.Book;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.JpaSpecificationExecutor;
import org.springframework.stereotype.Repository;

@Repository
public interface BookRepository extends JpaRepository<Book, Long>, JpaSpecificationExecutor<Book> {
    // JpaSpecificationExecutor giúp Repository hỗ trợ truyền Specification vào để tìm kiếm động
}
```

- **Mini-Task:** Hãy giải thích sự khác biệt giữa `JpaRepository` và `JpaSpecificationExecutor`.
- **Speaker Notes:** "Hãy tưởng tượng bạn đi mua sách. Nếu bạn chỉ có thể hỏi thủ kho theo các câu hỏi cố định sẵn trong kịch bản (ví dụ: 'Tìm sách Java', 'Tìm sách giá dưới 100k') thì rất bất tiện. Bạn muốn hỏi một câu ghép linh hoạt: 'Tìm sách Java mà giá dưới 100k và đang còn hàng'. JPA Specification chính là công cụ giúp thủ kho tự động lắp ghép các mẩu điều kiện của bạn thành một câu lệnh truy vấn hoàn chỉnh!"
- **Image Prompt:** A minimalist diagram on a white background showing dynamic building blocks assembly, representing modular query components combining together. A soft #c00000 glow highlights the assembled block. Clean flat vector.

---

## Slide 4: Triển Khai JPA Specifications Thực Chiến

- **Vấn đề thực tế:** Làm sao để viết code ghép các điều kiện tìm kiếm động (như tên chứa từ khóa và giá thấp hơn một mức cụ thể) một cách sạch sẽ và khoa học trong Spring Boot?
- **Nội dung cốt lõi:** Sử dụng `Specification` trong Spring Data JPA. Định nghĩa các Specification tĩnh cho từng thuộc tính và kết hợp chúng bằng cách sử dụng `.and()` hoặc `.or()`.
- **Code Snippet:**

```java
package com.bookstore.book.specification;

import com.bookstore.book.model.Book;
import org.springframework.data.jpa.domain.Specification;

public class BookSpecifications {
    // Lọc sách theo từ khóa trong tiêu đề (Không dùng mảng)
    public static Specification<Book> hasTitle(String title) {
        return (root, query, cb) -> title == null ? cb.conjunction() :
            cb.like(cb.lower(root.get("title")), "%" + title.toLowerCase() + "%");
    }

    // Lọc sách có giá nhỏ hơn hoặc bằng maxPrice
    public static Specification<Book> hasPriceLessThan(Double maxPrice) {
        return (root, query, cb) -> maxPrice == null ? cb.conjunction() :
            cb.lessThanOrEqualTo(root.get("price"), maxPrice);
    }
}
```

- **Mini-Task:** Viết thêm một method Specification `isActive(Boolean active)` để lọc sách theo trạng thái hoạt động.
- **Speaker Notes:** "Đây là cách chúng ta tạo ra các mảnh ghép logic. Mỗi hàm trả về một đối tượng `Specification`. Nếu tham số truyền vào là null (người dùng không chọn bộ lọc đó), ta dùng `cb.conjunction()` để bỏ qua điều kiện đó. Code cực kỳ gọn gàng và không sợ bị lỗi SQL Injection!"
- **Image Prompt:** Two jigsaw puzzle pieces on a white background labeled "hasTitle" and "hasPriceLessThan" matching together, glowing with #c00000 accents.

---

## Slide 5: Kết Hợp Specifications & Thực Thi Truy Vấn

- **Vấn đề thực tế:** Khi đã có các mảnh ghép Specification, làm sao để kết hợp chúng lại trong Service để thực hiện tìm kiếm và trả về kết quả cho Client?
- **Nội dung cốt lõi:** Trong Service, ta kết hợp các Specifications bằng phương thức `Specification.where()`, sau đó truyền vào hàm `findAll(spec)` của Repository. Kết quả trả về được xử lý bằng Stream API để chuyển đổi dữ liệu an toàn.
- **Code Snippet:**

```java
package com.bookstore.book.service;

import com.bookstore.book.model.Book;
import com.bookstore.book.repository.BookRepository;
import com.bookstore.book.specification.BookSpecifications;
import org.springframework.data.jpa.domain.Specification;
import org.springframework.stereotype.Service;
import java.util.List;
import java.util.stream.Collectors;

@Service
public class BookService {
    private final BookRepository bookRepository;
    public BookService(BookRepository bookRepository) { this.bookRepository = bookRepository; }

    public List<Book> searchBooks(String title, Double maxPrice) {
        Specification<Book> spec = Specification
            .where(BookSpecifications.hasTitle(title))
            .and(BookSpecifications.hasPriceLessThan(maxPrice));

        // Thực thi truy vấn động và trả về kết quả bằng Stream API (Không dùng mảng)
        return bookRepository.findAll(spec).stream()
                .collect(Collectors.toList());
    }
}
```

- **Mini-Task:** Hãy tích hợp thêm Specification `isActive(true)` vào hàm `searchBooks` trên để đảm bảo chỉ tìm sách đang hoạt động.
- **Speaker Notes:** "Nhìn vào hàm `searchBooks`, các bạn thấy việc kết hợp điều kiện tự nhiên như nói tiếng Anh vậy: `.where(hasTitle).and(hasPriceLessThan)`. Spring Data JPA và Hibernate sẽ tự động phân tích và tạo ra câu lệnh SQL tương thích chính xác với Database. Quá trình xử lý kết quả bằng Stream API cũng đảm bảo code cực kỳ sạch!"
- **Image Prompt:** A flow diagram on a white background showing criteria inputs entering a processor block and outputting a clean query, with a soft #c00000 glow highlighting the output.

---

## Slide 6: Tổng Kết

- **Vấn đề thực tế:** Đóng gói kiến thức thiết kế Database và Truy vấn động để hoàn thành Session 02.
- **Nội dung cốt lõi:**
  1. Tư duy **Database-per-service** là chìa khóa đảm bảo sự tự chủ và độc lập dữ liệu trong Microservices.
  2. Mapping Entity chuẩn xác giúp liên kết bảng DB vật lý với Object Java một cách dễ dàng qua Hibernate.
  3. **JPA Specifications** là giải pháp tối ưu cho bài toán tìm kiếm động phức tạp, giúp tái sử dụng code tốt hơn viết HQL hay SQL thuần.
- **Code Snippet:** Không có code.
- **Mini-Task:** Hãy viết một API Controller `/books/search` nhận các tham số `title` và `maxPrice` để gọi vào `BookService.searchBooks`.
- **Speaker Notes:** "Hôm nay chúng ta đã nắm giữ hai vũ khí cực kỳ quan trọng khi làm việc với Database trong dự án thực tế: Tư duy phân rã Database độc lập và kỹ thuật truy vấn động JPA Specifications. Đây cũng là bài học khép lại Session 02. Tuần sau, chúng ta sẽ bắt đầu bước vào Session 03 để tìm hiểu về Spring Cloud - vũ trụ thực sự của Microservices! Cảm ơn các bạn."
- **Image Prompt:** A minimalist vector map on a white background showing a flag pin glowing in red #c00000 labeled "DB Design & Specifications Completed", pointing to a bright road ahead.

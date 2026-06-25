# Session 06 - Lesson 01: Giới thiệu Giao Tiếp Đồng Bộ & OpenFeign

---

## Slide 1: Khi Ứng Dụng Cần Giao Tiếp Với "Thế Giới Bên Ngoài"
- **Vấn đề thực tế:** Ứng dụng trà sữa (Monolithic) của bạn đang quản lý đơn hàng rất tốt. Tuy nhiên, khách hàng muốn thanh toán qua Momo/VNPay hoặc tra cứu phí giao hàng từ đối tác vận chuyển. Hệ thống của ta phải "nói chuyện" với một hệ thống khác hoàn toàn.
- **Nội dung cốt lõi:** Giao tiếp đồng bộ (Synchronous Communication) qua HTTP REST. Dù toàn bộ logic của bạn nằm trong một khối (Monolithic), bạn vẫn phải giao tiếp qua mạng với các dịch vụ (API) bên ngoài. 
- **Code Snippet:** Không có code (Slide khái niệm)
- **Mini-Task:** Tưởng tượng lại project cũ của bạn, liệt kê 2 dịch vụ bên ngoài (External API) mà hệ thống của bạn có thể cần kết nối tới.
- **Speaker Notes:** "Các bạn nhớ lại cái nhà hàng trà sữa của chúng ta. Dù mọi thứ thu ngân, bếp núc đều nằm trong một nhà hàng (Monolithic), nhưng đến lúc cần giao hàng, thu ngân phải gọi điện ra ngoài cho shipper. Quá trình gọi điện ra ngoài đó chính là giao tiếp qua mạng với bên thứ 3."
- **Image Prompt:** Minimalist illustration on a white background showing a solid building icon (Monolithic App) communicating with a cloud icon (External API) via a red glowing (#c00000) dotted line representing a network connection. Clean and modern.

---

## Slide 2: Bản Chất Của Giao Tiếp Đồng Bộ (Synchronous)
- **Vấn đề thực tế:** Khi bạn quét mã QR thanh toán Momo tại quầy, thu ngân đứng chờ màn hình báo "Thành công" rồi mới đưa ly trà sữa cho bạn. Thu ngân bị "khóa" (block) tại chỗ.
- **Nội dung cốt lõi:** Giao tiếp đồng bộ nghĩa là: **Client gửi Request -> Đứng chờ (block) -> Server trả về Response -> Client mới tiếp tục chạy**. 
  - Ưu điểm: Quy trình tự nhiên, code chạy tuần tự từ trên xuống dưới, cực dễ debug. 
  - Nhược điểm: Nếu server đối tác bị nghẽn mạng, luồng xử lý của hệ thống ta cũng bị treo theo.
- **Code Snippet:** Không có code (Slide phân tích luồng)
- **Mini-Task:** Mở Postman, thử gọi một API công khai (như `api.github.com`) và nhìn thông số "Time" xem mất bao nhiêu milliseconds. Quá trình bạn phải đợi chính là giao tiếp đồng bộ.
- **Speaker Notes:** "Đồng bộ có nghĩa là 'chờ đợi'. Giống hệt như khi bạn gọi điện thoại, bạn hỏi một câu và phải áp tai vào nghe, không làm được việc khác cho đến khi người kia trả lời. Tính chất này rất dễ code nhưng lại có nguy cơ: nếu API đối tác lag (Time-Out), hệ thống của ta sẽ phải mòn mỏi chờ."
- **Image Prompt:** A minimalist timeline graphic on a transparent background showing a request arrow moving right, a pause/wait clock icon glowing in #c00000, and a response arrow returning left.

---

## Slide 3: Giải Pháp Gọi API Hiện Đại Với OpenFeign
- **Vấn đề thực tế:** Để gọi API bên ngoài, các thư viện cũ thường yêu cầu phải tự nối chuỗi URL, xử lý luồng mạng và parse JSON bằng tay cực kỳ cồng kềnh. Có cách nào chỉ cần khai báo "tôi muốn gọi API này" không?
- **Nội dung cốt lõi:** **OpenFeign** (Declarative REST Client). Đây là thư viện cực kỳ mạnh mẽ trong hệ sinh thái Spring. Bạn chỉ cần viết một Interface, đánh các annotation giống hệt Controller, Spring sẽ tự sinh code để gọi HTTP phía dưới nền.
- **Code Snippet:**
```java
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import java.util.List;

// Khai báo Interface gọi tới API của đối tác vận chuyển
@FeignClient(name = "shipping-client", url = "https://api.giaohang.com")
public interface ShippingClient {
    
    // Khai báo phương thức y hệt cách cấu hình Spring MVC
    @GetMapping("/v1/shipping/rates/{cityId}")
    List<ShippingRate> getShippingRates(@PathVariable("cityId") String cityId);
}
```
- **Mini-Task:** Hãy điền vào chỗ trống để hoàn thiện Feign Interface gọi API tra cứu thời tiết:
```java
@__________(name = "weather-client", url = "https://api.weather.com")
public interface WeatherClient {
    @__________("/today")
    WeatherInfo getTodayWeather();
}
```
- **Speaker Notes:** "Đỉnh cao của lập trình là không cần lập trình phần rườm rà! Các bạn thấy đó, với OpenFeign, ta không cần viết một dòng logic gọi mạng nào. Chỉ cần khai báo Interface, điền URL, mọi thao tác HTTP khó nhằn Feign sẽ tự động lo hết ở background."
- **Image Prompt:** A sleek, minimalist magic wand icon generating a clean piece of document, accented with a primary #c00000 glow on a white background, symbolizing automated code generation.

---

## Slide 4: Xử Lý Dữ Liệu Sau Khi Gọi API Ngoại Vi
- **Vấn đề thực tế:** Khi lấy được danh sách phí vận chuyển thô từ đối tác, ta phải lọc ra những gói giao hàng tiêu chuẩn (giá rẻ) để hiển thị cho khách, và tuyệt đối không dùng mảng hay vòng lặp truyền thống.
- **Nội dung cốt lõi:** Kết hợp OpenFeign và Java Stream API. Hứng dữ liệu Collection từ API ngoại vi, đẩy qua Stream để thao tác cực kỳ thanh lịch và an toàn.
- **Code Snippet:**
```java
import org.springframework.stereotype.Service;
import java.util.List;
import java.util.stream.Collectors;

@Service
public class OrderService {
    
    // Tiêm Feign Client vào dùng y như một class nội bộ
    private final ShippingClient shippingClient;

    public OrderService(ShippingClient shippingClient) {
        this.shippingClient = shippingClient;
    }

    public List<ShippingRate> getStandardRates(String cityId) {
        // Lấy list từ mạng và lọc bằng Stream API
        return shippingClient.getShippingRates(cityId).stream()
                .filter(rate -> rate.getType().equals("STANDARD"))
                .collect(Collectors.toList());
    }
}
```
- **Mini-Task:** Trong hàm trên, thêm một thao tác trung gian vào Stream (dùng `.map(...)`) để chỉ lấy ra thuộc tính `price` thay vì lấy cả Object `ShippingRate`.
- **Speaker Notes:** "Ở OrderService, ta Inject cái Feign Interface vào dùng mượt như thể nó đang nằm chung mã nguồn. Sau đó, hứng List trả về và đẩy qua Stream API. Code hoàn toàn sạch sẽ, không có dấu vết của mảng hay vòng lặp for, một phong cách lập trình cực kỳ hiện đại."
- **Image Prompt:** Two clean gears representing 'Feign' and 'Stream' seamlessly working together. The gears have flat minimalist aesthetics on a white background with #c00000 accent details.

---

## Slide 5: Tổng Kết
- **Vấn đề thực tế:** Đúc kết kiến thức giao tiếp mạng để sẵn sàng thực hành.
- **Nội dung cốt lõi:** 
  1. Ứng dụng Monolithic vẫn có lúc cần giao tiếp mạng với API bên ngoài (Đồng bộ - Synchronous).
  2. Giao tiếp đồng bộ ưu điểm là đơn giản, nhược điểm là phải "chờ đợi" và có rủi ro đứng máy dây chuyền.
  3. Để gọi API, hãy loại bỏ hoàn toàn các thư viện cũ. **OpenFeign** là tiêu chuẩn cho thiết kế hiện đại vì tính ngắn gọn (Declarative).
- **Code Snippet:** Không có code.
- **Mini-Task:** Chuẩn bị cho buổi thực hành: Khởi tạo một project Spring Boot mới và tích hợp dependency `spring-cloud-starter-openfeign`.
- **Speaker Notes:** "Bài hôm nay chúng ta nắm tư tưởng giao tiếp đồng bộ và công cụ OpenFeign. Tư duy này rất quan trọng, là bước đệm hoàn hảo để sau này khi hệ thống tiến lên Microservice, các module nội bộ của các bạn cũng sẽ gọi nhau bằng chính OpenFeign này. Buổi sau ta sẽ thực hành gõ code nhé!"
- **Image Prompt:** A minimalist checklist with a checkmark glowing in #c00000 on a white background, representing successfully understanding the core concepts.

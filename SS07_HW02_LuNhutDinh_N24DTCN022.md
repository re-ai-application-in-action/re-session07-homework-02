# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

**Họ và tên:** Lu Nhựt Đình
**Mã sinh viên:** N24DTCN022

## 1. Nội dung Prompt sau khi tối ưu

```text
Hãy đóng vai trò là một Chuyên gia Gỡ lỗi Java (Java Debugger) cực kỳ am hiểu về Spring Boot. Tôi đang gặp lỗi sập chương trình với ngoại lệ `NullPointerException` tại lớp `PaymentProcessor`.

[Ngữ cảnh - Context]
Mã nguồn gây lỗi:
import java.util.Map;
public class PaymentProcessor {
    private Map<String, Double> exchangeRates;
    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency);
        return amount * rate;
    }
}

Dấu vết lỗi (Stack Trace):
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null at PaymentProcessor.processPayment(PaymentProcessor.java:7) at Main.main(Main.java:8)

[Ràng buộc - Constraints]
1. Hãy giải thích ngắn gọn nguyên nhân gốc rễ (Root Cause) của lỗi này.
2. Cung cấp mã nguồn Java đã được sửa lỗi bằng cách khởi tạo bản đồ (map). Bắt buộc phải sử dụng `ConcurrentHashMap` vì đây là ứng dụng Spring Boot cần đảm bảo Thread-safe (an toàn đa luồng).
3. Đảm bảo mã nguồn sau khi sửa không phá vỡ tính bao đóng (Encapsulation) của OOP (Không thay đổi Access Modifier của biến `exchangeRates`).

[Định dạng - Format]
Đưa ra lời giải thích bằng văn bản tiếng Việt rõ ràng, sau đó cung cấp mã nguồn Java hoàn chỉnh đã sửa lỗi nằm trong khối code markdown.
```

## 2. Mã nguồn Java đã sửa và giải thích (Phản hồi từ AI)

```text
Chào bạn, dưới góc độ của một Chuyên gia gỡ lỗi Java, tôi xin giải thích nguyên nhân và cách khắc phục sự cố này.

**Nguyên nhân gốc rễ (Root Cause):**
Dựa vào Stack Trace, chương trình bị văng `NullPointerException` tại dòng số 7. Nguyên nhân là do biến `exchangeRates` thuộc kiểu `Map<String, Double>` mới chỉ được khai báo nhưng chưa hề được cấp phát bộ nhớ (khởi tạo đối tượng). Vì vậy, giá trị mặc định của nó là `null`. Khi bạn gọi phương thức `.get(currency)` trên một tham chiếu `null`, JVM sẽ ném ra lỗi ngay lập tức.

**Giải pháp an toàn đa luồng:**
Trong môi trường Spring Boot, các lớp xử lý (như Service/Processor) thường hoạt động theo cơ chế Singleton, nghĩa là có nhiều luồng (Thread) có thể truy cập biến `exchangeRates` cùng một lúc. Do đó, tôi đã khởi tạo biến này bằng `ConcurrentHashMap` thay vì `HashMap` thông thường để tránh rủi ro Race Condition, đồng thời vẫn giữ nguyên từ khóa `private` để bảo toàn tính đóng gói (Encapsulation).

**Mã nguồn Java hoàn chỉnh:**
```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    // Sửa lỗi: Khởi tạo Map bằng ConcurrentHashMap để đảm bảo Thread-safe trong Spring Boot.
    // Vẫn giữ private để tuân thủ tính Encapsulation.
    private Map<String, Double> exchangeRates = new ConcurrentHashMap<>(); 

    public double processPayment(String currency, double amount) {
        // Biến exchangeRates giờ đã được cấp phát, gọi .get() sẽ an toàn
        // (Lưu ý: trong thực tế cần check thêm trường hợp rate trả về null nếu currency không tồn tại)
        Double rate = exchangeRates.get(currency);
        
        if (rate == null) {
            throw new IllegalArgumentException("Không tìm thấy tỷ giá cho loại tiền tệ: " + currency);
        }
        
        return amount * rate;
    }
}
```
```

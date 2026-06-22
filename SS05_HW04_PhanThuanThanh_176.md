# BÀI 4: Phân tích & Lựa chọn (Prompt học kiến thức kỹ thuật nâng cao)

**Đáp án lựa chọn:** Phương án B

### 1. Phân tích chi tiết tại sao Phương án B là tối ưu nhất
Phương án B là một prompt xuất sắc dành cho việc tự học công nghệ mới vì nó áp dụng hoàn hảo các nguyên tắc sư phạm và kỹ thuật thiết kế prompt nâng cao:
* **Level-based Explanation (Giải thích đa cấp độ):** AOP là một khái niệm cực kỳ trừu tượng. Việc yêu cầu AI dùng phép ẩn dụ thực tế (trạm thu phí/bộ lọc camera) giúp não bộ người học dễ dàng liên kết và hình dung cơ chế hoạt động trước. Sau khi đã hiểu bản chất (Mental Model), người học mới tiếp xúc với các thuật ngữ hàn lâm (Pointcut, Advice), giúp triệt tiêu cảm giác bị ngợp kiến thức.
* **Comparative Analysis (Phân tích so sánh):** Lập bảng so sánh giữa AOP và OOP giúp định vị rõ ranh giới kiến thức. Người học sẽ nhận ra ngay AOP không sinh ra để thay thế OOP, mà để giải quyết điểm yếu của OOP (sự lặp lại mã nguồn ở các logic cắt ngang như logging, bảo mật).
* **Practical Examples (Ví dụ thực tiễn):** Kết nối ngay lý thuyết vào thực hành bằng một đoạn code có chủ đích rõ ràng, ngắn gọn và có giải nghĩa tiếng Việt, giúp người học có thể tự chạy thử (hands-on) và nghiệm thu kiến thức lập tức.

### 2. Phân tích lý do loại trừ các phương án còn lại
* **Phương án A (Quá sơ sài - Zero-shot):** Prompt này sẽ khiến AI trả về một định nghĩa mang tính "từ điển" khô khan, copy từ các tài liệu document chính thức. Người học sẽ bị ném thẳng vào một mớ thuật ngữ hàn lâm ngay từ câu đầu tiên và rất khó để hiểu bản chất thực sự của AOP.
* **Phương án C (Tư duy thợ gõ - Task-oriented):** Phương án này hoàn toàn bỏ qua mục tiêu "Học và Hiểu". AI sẽ lập tức nhả ra một đoạn code và file cấu hình xml để bạn copy-paste cho xong việc. Kết quả là code có thể chạy được, nhưng người lập trình viên hoàn toàn mù tịt về nguyên lý cốt lõi, mất đi năng lực bảo trì và mở rộng hệ thống sau này.

---

### 3. Mã nguồn Java ví dụ Aspect ghi log (Do AI sinh ra từ Phương án B)

*Dưới đây là phần mã nguồn minh họa khái niệm AOP do AI (đóng vai System Architect) sinh ra:*

```java
import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.After;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

/**
 * Lớp LoggingAspect đóng vai trò là một "Aspect" (Khía cạnh).
 * Nó giống như một "trạm kiểm soát" tự động đứng chặn trước và sau các hàm Service.
 */
@Aspect
@Component
public class LoggingAspect {

    private final Logger log = LoggerFactory.getLogger(this.getClass());
    
    // Lưu trữ thời gian bắt đầu (dùng ThreadLocal để an toàn trong môi trường đa luồng)
    private ThreadLocal<Long> startTime = new ThreadLocal<>();

    /**
     * @Before là một "Advice" (Hành động can thiệp).
     * "execution(* com.yourproject.service.*.*(..))" chính là "Pointcut" (Tọa độ điểm cắt).
     * -> Ý nghĩa: Cứ mỗi khi BẤT KỲ hàm nào trong package 'service' chuẩn bị chạy, hãy thực hiện đoạn code này trước.
     */
    @Before("execution(* com.yourproject.service.*.*(..))")
    public void logBefore(JoinPoint joinPoint) {
        startTime.set(System.currentTimeMillis());
        // joinPoint.getSignature().getName() giúp lấy ra tên của hàm đang được gọi
        log.info("==> [AOP LOG] Đang chuẩn bị thực thi hàm: {}", joinPoint.getSignature().getName());
    }

    /**
     * @After là hành động can thiệp được kích hoạt ngay sau khi hàm Service chạy xong.
     */
    @After("execution(* com.yourproject.service.*.*(..))")
    public void logAfter(JoinPoint joinPoint) {
        long timeTaken = System.currentTimeMillis() - startTime.get();
        log.info("<== [AOP LOG] Hàm {} đã chạy xong. Tổng thời gian thực thi: {} ms", 
                 joinPoint.getSignature().getName(), timeTaken);
        
        // Xóa bộ nhớ ThreadLocal để tránh tràn RAM
        startTime.remove(); 
    }
}
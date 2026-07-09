# BÀI 1: Thực hành Tối ưu hóa Lưu trữ Giỏ hàng (What-if Scenario & Multiple Options)

## 1. Phân tích bối cảnh và lý do cần thiết kế prompt đa chiều
Giỏ hàng (Shopping Cart) của trang thương mại điện tử SpeedyCart là một tài nguyên có tần suất thay đổi dữ liệu cực cao. Việc người dùng liên tục thêm, sửa số lượng hoặc xóa sản phẩm nếu được ghi thẳng xuống cơ sở dữ liệu quan hệ (RDBMS) sẽ tạo ra tải IO (Input/Output) khổng lồ, gây nghẽn cổ chai cơ sở dữ liệu và tăng độ trễ mạng (Latency) cho người dùng. 

Để giải quyết bài toán này, ta cần thiết kế một prompt đa chiều tích hợp **Multiple Options** nhằm có nhiều lựa chọn công nghệ, **Trade-offs** để có cái nhìn trực quan khi so sánh giữa tốc độ đọc/ghi và rủi ro mất mát dữ liệu, và đặc biệt là kịch bản giả định **What-if** (Redis sập) để thiết kế cơ chế khôi phục (recovery/fallback), đảm bảo tính sẵn sàng cao của hệ thống.

---

## 2. Nội dung Prompt tối ưu thiết kế

```text
Hãy đóng vai trò là Kiến trúc sư hệ thống (System Architect) cho dự án SpeedyCart. Tôi cần thiết kế một giải pháp tối ưu hơn để lưu trữ dữ liệu giỏ hàng tạm thời của người dùng do cơ sở dữ liệu SQL hiện tại đang bị quá tải.

Nhiệm vụ của bạn:
1. (Multiple Options): Đề xuất ít nhất 3 phương án công nghệ lưu trữ dữ liệu giỏ hàng tạm thời (ví dụ: SQL Database, In-memory Redis Cache, và Client-side Cookie/Session).
2. (Trade-offs): Lập bảng so sánh chi tiết giữa 3 phương án trên theo các tiêu chí: Tốc độ đọc/ghi, Tính đồng nhất dữ liệu (Data Consistency), Khả năng chịu lỗi/mất mát dữ liệu (Durability), và Độ phức tạp triển khai/vận hành.
3. (What-if Scenario): Trả lời câu hỏi giả định: "Chuyện gì xảy ra nếu cụm máy chủ Redis đột ngột bị sập hoặc mất nguồn điện? Làm thế nào để đảm bảo giỏ hàng của khách hàng không bị biến mất hoàn toàn? Hãy gợi ý cấu hình cơ chế Persistence RDB/AOF của Redis kết hợp cơ chế fallback tự động ghi tạm xuống SQL."
4. (Implementation): Cung cấp đoạn mã cấu hình kết nối Redis (RedisTemplate) bằng Java Spring Boot an toàn và chuẩn xác.
```

---

## 3. Minh chứng chạy thực tế (Phản hồi của AI)

```markdown
### Phản hồi từ AI (System Architect Agent):

#### 1. So sánh các phương án lưu trữ giỏ hàng (Multiple Options & Trade-offs)

| Tiêu chí | Phương án 1: SQL Database (RDBMS) | Phương án 2: In-memory Cache (Redis) | Phương án 3: Client-side (Cookie/Session) |
| :--- | :--- | :--- | :--- |
| **Tốc độ đọc/ghi** | Chậm (do nghẽn I/O đĩa cứng). | Cực nhanh (xử lý trực tiếp trên RAM, <1ms). | Nhanh với client, nhưng tăng dung lượng HTTP request header. |
| **Đồng nhất dữ liệu** | Rất cao (đảm bảo tính ACID). | Đạt mức Eventual Consistency hoặc Strong. | Dễ bị lệch nếu user đổi thiết bị truy cập. |
| **Khả năng chịu lỗi** | Rất cao (dữ liệu bền vững). | Trung bình (cần bật cơ chế Persistence). | Thấp (nếu user xóa cookie/cache trình duyệt). |
| **Độ phức tạp** | Thấp (đang dùng sẵn có). | Trung bình (cần cài đặt và quản trị Redis). | Thấp, cấu hình chủ yếu ở Client/Web. |

---

#### 2. Kịch bản giả định (What-if Scenario) - Giải quyết Redis crash
Nếu cụm Redis đột ngột sập, để bảo toàn giỏ hàng của khách hàng, ta áp dụng hai tầng bảo vệ:
1. **Tại tầng Redis (Persistence):** Cấu hình kết hợp đồng thời **RDB (Redis Database)** và **AOF (Append Only File)**. RDB tạo snapshot định kỳ (ví dụ mỗi 5 phút), còn AOF ghi nhận lại mọi câu lệnh ghi vào log theo từng giây (`appendfsync everysec`). Khi khởi động lại, Redis sẽ nạp AOF để khôi phục dữ liệu gần như đầy đủ.
2. **Cơ chế Fallback ghi tạm xuống SQL (Write-behind / Cache-aside biến thể):** Thiết kế mã nguồn ứng dụng sao cho khi gặp `RedisConnectionFailureException`, chương trình sẽ tự động chuyển hướng (Fallback) đọc/ghi trực tiếp xuống bảng tạm giỏ hàng trong cơ sở dữ liệu SQL. Đồng thời, kích hoạt một hàng đợi nội bộ hoặc luồng chạy ngầm để đồng bộ ngược lại từ SQL lên Redis khi Redis online trở lại.

---

#### 3. Mã nguồn cấu hình Java Spring Boot RedisTemplate an toàn

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;

@Configuration
public class RedisConfig {

    @Bean
    public RedisConnectionFactory redisConnectionFactory() {
        // Sử dụng Lettuce làm client kết nối mặc định
        return new LettuceConnectionFactory();
    }

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory connectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);

        // Sử dụng String để serialize các key
        template.setKeySerializer(new StringRedisSerializer());
        template.setHashKeySerializer(new StringRedisSerializer());

        // Sử dụng JSON serializer cho value để dễ dàng map sang các DTO/Object trong Java
        GenericJackson2JsonRedisSerializer jsonSerializer = new GenericJackson2JsonRedisSerializer();
        template.setValueSerializer(jsonSerializer);
        template.setHashValueSerializer(jsonSerializer);

        template.afterPropertiesSet();
        return template;
    }
}
```
```

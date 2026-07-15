# SS10_HW04_NguyenLeVu_N24DTCN094

# Bài 4: Xây Dựng Yêu Cầu Phi Chức Năng - NFR

## 1. Nội dung Prompt thiết kế cho Antigravity

```text
Bạn hãy đóng vai trò là System Architect kiêm Technical Business Analyst có kinh nghiệm viết tài liệu Non-Functional Requirements (NFR) cho hệ thống thương mại điện tử sử dụng Java Spring Boot, MySQL và JWT Authentication.

Bối cảnh:
Hệ thống Shop AI / Guai-api cần chuẩn bị hạ tầng cho các sự kiện traffic lớn như flash sale, chiến dịch marketing hoặc ngày sale cao điểm. Khách hàng yêu cầu bổ sung phần Đặc tả Yêu cầu Phi chức năng (Non-Functional Requirements - NFR) vào tài liệu hệ thống để đảm bảo chất lượng vận hành.

Hệ thống hiện có các nhóm chức năng chính:
- Tra cứu danh sách sản phẩm.
- Xem chi tiết sản phẩm.
- Tìm kiếm và lọc sản phẩm.
- Đăng nhập và xác thực người dùng bằng JWT.
- Phân quyền truy cập bằng RBAC.
- Lưu trữ dữ liệu chính trên MySQL.

Mục tiêu:
Hãy phân tích hệ thống Guai-api và sinh ra phần tài liệu Non-Functional Requirements cho 3 khía cạnh bắt buộc sau:
1. Thời gian phản hồi tối đa cho các endpoint tra cứu sản phẩm.
2. Hiệu suất cơ sở dữ liệu MySQL, đặc biệt là chiến lược Indexing.
3. Độ trễ và an toàn bảo mật của luồng cấp phát/xác thực JWT.

Ràng buộc phân tích:
1. Đối với Response Time:
   - Phải đưa ra chỉ tiêu kỹ thuật cụ thể, có thể đo được.
   - Phân biệt các endpoint:
     - GET /api/v1/products
     - GET /api/v1/products/{id}
     - GET /api/v1/products/search
     - GET /api/v1/categories/{id}/products
   - Cần có mục tiêu p95 hoặc p99 latency.
   - Cần nêu điều kiện đo như số lượng người dùng đồng thời hoặc trạng thái cache.

2. Đối với MySQL Performance:
   - Phải đề xuất chiến lược Indexing rõ ràng.
   - Gợi ý index cho các cột thường dùng để lọc/tìm kiếm/sắp xếp:
     - product.id
     - product.category_id
     - product.status
     - product.name
     - product.price
     - product.created_at
   - Phải nêu mục tiêu giảm full table scan.
   - Phải nêu yêu cầu kiểm tra query plan bằng EXPLAIN.
   - Phải nêu lưu ý không tạo index dư thừa gây chậm INSERT/UPDATE.

3. Đối với JWT Latency & Security:
   - Phải đưa ra chỉ tiêu thời gian tối đa cho việc cấp token khi login.
   - Phải đưa ra chỉ tiêu thời gian tối đa cho việc xác thực JWT trên mỗi request.
   - Phải nêu yêu cầu token expiration.
   - Phải nêu cơ chế xử lý token expired.
   - Phải nêu yêu cầu không log full JWT.
   - Phải nêu yêu cầu bảo vệ secret/private key.
   - Phải nêu yêu cầu RBAC check sau khi token hợp lệ.

Định dạng đầu ra:
Hãy xuất kết quả dưới dạng Markdown Table với các cột:
- NFR ID
- Nhóm NFR
- Yêu cầu phi chức năng
- Chỉ tiêu đo lường cụ thể
- Điều kiện áp dụng
- Chiến lược/giải pháp đề xuất
- Mức độ ưu tiên
- Cách kiểm chứng

Ngôn ngữ:
- Viết bằng tiếng Việt.
- Văn phong rõ ràng, phù hợp tài liệu SRS.
- Không viết chung chung. Mỗi NFR phải có chỉ số đo lường cụ thể.
```

---

## 2. Bảng tài liệu NFR do AI sinh ra

| NFR ID | Nhóm NFR | Yêu cầu phi chức năng | Chỉ tiêu đo lường cụ thể | Điều kiện áp dụng | Chiến lược/giải pháp đề xuất | Mức độ ưu tiên | Cách kiểm chứng |
|---|---|---|---|---|---|---|---|
| NFR-PERF-01 | Response Time - Product List | Endpoint `GET /api/v1/products` phải phản hồi nhanh khi người dùng xem danh sách sản phẩm | p95 <= 500ms, p99 <= 900ms | Áp dụng khi hệ thống có tối đa 1,000 người dùng đồng thời và dữ liệu sản phẩm đã được phân trang | Bắt buộc dùng pagination, giới hạn page size mặc định 20-50 item, cache danh sách sản phẩm phổ biến nếu cần | High | Dùng JMeter/k6 test tải 1,000 concurrent users và đo p95/p99 latency |
| NFR-PERF-02 | Response Time - Product Detail | Endpoint `GET /api/v1/products/{id}` phải phản hồi nhanh khi người dùng xem chi tiết sản phẩm | p95 <= 300ms, p99 <= 700ms | Áp dụng với sản phẩm tồn tại và database hoạt động bình thường | Tạo index/primary key trên `product.id`, cân nhắc cache product detail cho sản phẩm có traffic cao | High | Gọi API product detail với nhiều productId khác nhau, kiểm tra latency và query plan |
| NFR-PERF-03 | Response Time - Product Search | Endpoint `GET /api/v1/products/search` phải phản hồi trong thời gian chấp nhận được khi người dùng tìm kiếm sản phẩm | p95 <= 800ms, p99 <= 1,500ms | Áp dụng với truy vấn tìm kiếm theo keyword, category, price và status | Tạo index phù hợp cho `name`, `category_id`, `status`, `price`; cân nhắc full-text index cho tìm kiếm tên sản phẩm | High | Test với tập dữ liệu lớn, kiểm tra EXPLAIN để đảm bảo không full table scan không cần thiết |
| NFR-PERF-04 | Response Time - Category Products | Endpoint `GET /api/v1/categories/{id}/products` phải phản hồi ổn định khi lọc sản phẩm theo danh mục | p95 <= 600ms, p99 <= 1,000ms | Áp dụng khi danh mục có nhiều sản phẩm và request có phân trang | Tạo composite index trên `(category_id, status, created_at)` hoặc `(category_id, status, price)` tùy pattern sort/filter | High | Kiểm thử endpoint với category có nhiều sản phẩm, đo latency và kiểm tra EXPLAIN |
| NFR-PERF-05 | Scalability - Peak Traffic | Hệ thống phải duy trì khả năng phản hồi ổn định trong sự kiện traffic lớn | Tối thiểu chịu được 1,000 concurrent users với error rate < 1% | Áp dụng trong flash sale hoặc chiến dịch marketing | Horizontal scaling backend, connection pool hợp lý, cache dữ liệu đọc nhiều, rate limit các endpoint nhạy cảm | High | Chạy load test bằng JMeter/k6, theo dõi CPU, RAM, DB connection và error rate |
| NFR-DB-01 | MySQL Indexing - Primary Lookup | Truy vấn chi tiết sản phẩm theo ID không được quét toàn bảng | Query theo `product.id` phải dùng PRIMARY KEY hoặc unique index | Áp dụng cho `GET /api/v1/products/{id}` | Đảm bảo `product.id` là primary key | High | Dùng `EXPLAIN SELECT * FROM product WHERE id = ?` |
| NFR-DB-02 | MySQL Indexing - Category Filter | Truy vấn sản phẩm theo danh mục phải được tối ưu bằng index | Query lọc theo `category_id` không được full table scan khi dữ liệu lớn | Áp dụng cho danh sách sản phẩm theo category | Tạo index trên `product.category_id`; nếu thường lọc thêm status thì dùng composite index `(category_id, status)` | High | Dùng EXPLAIN kiểm tra cột key được sử dụng |
| NFR-DB-03 | MySQL Indexing - Product Status | Các truy vấn chỉ hiển thị sản phẩm đang bán phải được tối ưu | Query lọc `status = ACTIVE` phải sử dụng index khi kết hợp với category/search | Áp dụng cho product listing, category listing và search | Tạo composite index như `(status, category_id)` hoặc `(category_id, status)` tùy thứ tự điều kiện phổ biến | Medium | Kiểm tra query plan với các câu query thực tế |
| NFR-DB-04 | MySQL Indexing - Product Name Search | Tìm kiếm tên sản phẩm phải có chiến lược index phù hợp | Với tìm kiếm keyword, p95 <= 800ms trong điều kiện dữ liệu lớn | Áp dụng cho `GET /api/v1/products/search?keyword=` | Cân nhắc FULLTEXT index trên `product.name`; tránh query dạng `%keyword%` trên bảng lớn nếu không có search engine | High | Dùng EXPLAIN và benchmark nhiều keyword phổ biến |
| NFR-DB-05 | MySQL Indexing - Price Filter/Sort | Truy vấn lọc hoặc sắp xếp theo giá phải được tối ưu | Query lọc khoảng giá không được gây full table scan lớn | Áp dụng khi user lọc sản phẩm theo khoảng giá hoặc sort theo giá | Tạo index trên `price`, hoặc composite index `(category_id, status, price)` nếu lọc theo category/status trước | Medium | Test query với price range và kiểm tra EXPLAIN |
| NFR-DB-06 | MySQL Indexing - Newest Products | Truy vấn sản phẩm mới nhất phải được tối ưu | Query sort theo `created_at` phải phản hồi p95 <= 600ms | Áp dụng cho trang danh sách sản phẩm mới hoặc sort newest | Tạo index trên `created_at`, hoặc composite index `(status, created_at)` cho sản phẩm đang bán | Medium | Dùng EXPLAIN kiểm tra sort có dùng index hay tạo filesort |
| NFR-DB-07 | MySQL Query Plan Control | Các query quan trọng phải được kiểm tra query plan trước khi release | 100% query product listing/search chính phải được kiểm tra bằng EXPLAIN | Áp dụng trước UAT và production release | Lưu lại query plan cho các query trọng yếu; tối ưu nếu thấy full table scan bất hợp lý | High | Review EXPLAIN trong checklist release |
| NFR-DB-08 | MySQL Index Governance | Không được tạo index dư thừa gây chậm thao tác ghi | Số lượng index phải được review định kỳ; index không dùng cần loại bỏ | Áp dụng cho bảng product và các bảng có tần suất ghi cao | Theo dõi slow query log, index usage; tránh tạo nhiều index trùng lặp | Medium | Review schema và thống kê index usage sau mỗi sprint |
| NFR-JWT-01 | JWT Token Issuing Latency | Quá trình đăng nhập và cấp JWT phải phản hồi nhanh | p95 <= 500ms, p99 <= 1,000ms cho endpoint login | Áp dụng khi thông tin đăng nhập hợp lệ và database/auth service hoạt động bình thường | Tối ưu truy vấn user, dùng password hashing đúng chuẩn nhưng cấu hình cost phù hợp, tạo JWT nhẹ | High | Load test endpoint login và đo latency |
| NFR-JWT-02 | JWT Verification Latency | Việc xác thực JWT trên mỗi request không được gây nghẽn hệ thống | Thời gian verify token <= 20ms ở p95 cho mỗi request | Áp dụng cho các API cần xác thực | Verify chữ ký JWT tại filter, tránh gọi database ở mọi request nếu không cần thiết; cache user authority nếu phù hợp | High | Đo latency tại Security Filter hoặc middleware |
| NFR-JWT-03 | JWT Expiration Policy | Access token phải có thời gian hết hạn rõ ràng | Access token hết hạn trong khoảng 15-60 phút tùy chính sách bảo mật | Áp dụng cho toàn bộ phiên đăng nhập | Thiết lập `exp` claim; dùng refresh token nếu cần duy trì phiên dài | High | Kiểm thử token hết hạn và đảm bảo API trả 401 |
| NFR-JWT-04 | JWT Expired Handling | Token hết hạn phải bị từ chối an toàn | 100% request dùng expired token phải trả HTTP 401 | Áp dụng khi token đã quá thời gian `exp` | Security Filter kiểm tra expiration trước khi vào business logic; trả error code `TOKEN_EXPIRED` | High | Viết integration test với expired token |
| NFR-JWT-05 | JWT Logging Security | Hệ thống không được log toàn bộ JWT hoặc thông tin nhạy cảm | 0 log chứa full access token, refresh token hoặc password | Áp dụng cho login, auth filter và exception handler | Mask token khi log, chỉ log token hash ngắn hoặc requestId nếu cần truy vết | High | Kiểm tra log ở môi trường test/UAT |
| NFR-JWT-06 | JWT Secret/Key Protection | Secret/private key dùng ký JWT phải được bảo vệ | Secret không được hardcode trong source code hoặc commit lên Git | Áp dụng cho mọi môi trường deploy | Lưu secret trong environment variable, secret manager hoặc vault; phân quyền truy cập key | High | Review source code, pipeline config và secret storage |
| NFR-JWT-07 | JWT RBAC Check | Sau khi token hợp lệ, hệ thống phải kiểm tra quyền RBAC trước khi cho truy cập tài nguyên | 100% endpoint yêu cầu quyền phải có kiểm tra role/permission | Áp dụng cho API admin/staff/customer có phân quyền | Áp dụng annotation/middleware kiểm tra role; mapping endpoint với permission rõ ràng | High | Test user role thấp gọi API role cao phải nhận HTTP 403 |
| NFR-JWT-08 | JWT Failure Response Consistency | Các lỗi xác thực/phân quyền phải trả response thống nhất | Unauthorized trả 401, Forbidden trả 403, response có errorCode rõ ràng | Áp dụng cho toàn bộ API bảo vệ bằng JWT | Chuẩn hóa response trong AuthenticationEntryPoint và AccessDeniedHandler | Medium | Kiểm thử token thiếu, token sai, token expired và thiếu quyền |
| NFR-OBS-01 | Monitoring & Alerting | Hệ thống cần theo dõi latency và lỗi của product API và JWT filter | Có dashboard p95/p99 latency, error rate, DB slow query | Áp dụng trong UAT và Production | Tích hợp metrics, log aggregation, slow query log, alert khi latency vượt ngưỡng | Medium | Kiểm tra dashboard và cảnh báo khi chạy load test |
| NFR-REL-01 | Graceful Degradation | Khi traffic tăng cao, hệ thống phải ưu tiên duy trì các API đọc sản phẩm quan trọng | Product listing/detail không được sập toàn bộ khi một phần hệ thống quá tải | Áp dụng trong sự kiện traffic lớn | Dùng cache, timeout, rate limit, circuit breaker cho các luồng phụ | Medium | Chaos/load test trong môi trường staging |

---

## 3. Kết luận

Prompt tối ưu cho NFR cần buộc AI đưa ra chỉ số đo lường cụ thể, không chỉ mô tả chung chung như “hệ thống phải nhanh” hoặc “database phải tối ưu”. Với hệ thống Shop AI/Guai-api, 3 nhóm NFR quan trọng nhất là:

- **Response Time** cho endpoint tra cứu sản phẩm.
- **MySQL Performance** thông qua chiến lược indexing và kiểm tra query plan.
- **JWT Latency & Security** để đảm bảo xác thực nhanh nhưng vẫn an toàn.

Bảng NFR trên có thể dùng trực tiếp trong tài liệu SRS để Developer, Tester và DevOps có căn cứ triển khai, kiểm thử và giám sát hệ thống trong các sự kiện traffic lớn.

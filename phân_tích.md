
Phần 1 – Phân tích logic
Vai trò của UserDetailsService:

Là cầu nối giữa Spring Security và nguồn dữ liệu người dùng (database).

Khi người dùng đăng nhập, Spring Security gọi loadUserByUsername() để lấy thông tin user, mật khẩu đã mã hóa, và danh sách roles.

Nhờ đó, hệ thống xác thực và phân quyền dựa trên dữ liệu thực tế, thay vì user cứng trong bộ nhớ.

Vai trò của PasswordEncoder:

Dùng để mã hóa mật khẩu khi lưu vào DB và so khớp mật khẩu khi đăng nhập.

Nếu không có PasswordEncoder, Spring Security không thể xác thực đúng vì mật khẩu trong DB đã được mã hóa.

Nguy hiểm khi lưu mật khẩu plain text hoặc dùng NoOpPasswordEncoder:

Plain text: hacker chỉ cần truy cập DB là lấy toàn bộ mật khẩu.

NoOpPasswordEncoder: không mã hóa gì cả, coi mật khẩu trong DB là dạng thuần túy. Đây là lỗ hổng cực lớn, vì chỉ cần rò rỉ DB là mất toàn bộ tài khoản.

Dù DB có bảo mật mạng mạnh, dữ liệu plain text vẫn dễ bị lộ qua backup, log, hoặc lỗi lập trình.

Tại sao nên dùng BCryptPasswordEncoder:

BCrypt là thuật toán mã hóa một chiều, không thể giải ngược ra mật khẩu gốc.

Có cơ chế salt ngẫu nhiên, chống tấn công rainbow table.

Có thể cấu hình độ phức tạp (strength), khiến brute-force cực kỳ tốn thời gian.

Được khuyến nghị rộng rãi trong các ứng dụng web hiện đại.

Phần 2 – Sơ đồ luồng kiến trúc giải pháp
Dưới đây là sơ đồ mô tả cách Spring Security tương tác với CustomUserDetailsService và PasswordEncoder trong quá trình đăng nhập:

mermaid
graph TD
A[Client gửi request /login với username + password] --> B[Spring Security FilterChain]
B --> C[AuthenticationManager]
C --> D[DaoAuthenticationProvider]
D --> E[CustomUserDetailsService.loadUserByUsername()]
E --> F[Database: Truy xuất user, mật khẩu mã hóa, roles]
F --> E
E --> D
D --> G[PasswordEncoder.matches(rawPassword, encodedPassword)]
G -->|So khớp thành công| H[Authentication thành công -> tạo SecurityContext]
G -->|Sai mật khẩu| I[Từ chối truy cập: 401 Unauthorized]
H --> J[Client nhận token/session -> truy cập API theo roles]
Giải thích sơ đồ:

Người dùng gửi username + password.

Spring Security chuyển qua AuthenticationManager → DaoAuthenticationProvider.

Provider gọi CustomUserDetailsService để lấy thông tin user từ DB.

Mật khẩu trong DB đã mã hóa bằng BCrypt.

PasswordEncoder.matches() so sánh mật khẩu người dùng nhập với mật khẩu mã hóa trong DB.

Nếu đúng, tạo Authentication và lưu vào SecurityContext.

Nếu sai, trả về lỗi 401.
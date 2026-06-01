Phần 1 - Phân tích logic:
1. Vai trò của 2 thành phần:
   - UserDetailsService: Vào Database tìm người dùng theo username -> Đóng gói thông tin và quyền hạn (Roles) trả về cho Spring Security.
   - PasswordEncoder: Lấy mật khẩu thô người dùng vừa nhập để so khớp với mật khẩu mã hóa lấy ra từ Database.
2. Sự nguy hiểm của Plain Text / NoOpPasswordEncoder:
   - Lộ diện toàn bộ: Nếu bị hacker hack Database hoặc nhân viên nội bộ xem trộm, toàn bộ mật khẩu của người dùng sẽ bị lộ ngay lập tức vì không có mã hóa bảo vệ.
3. Lý do BCrypt được khuyên dùng:
   - Salt (Muối): Tự động thêm chuỗi ngẫu nhiên khi băm. Cùng 1 mật khẩu giống nhau sẽ ra các chuỗi lưu trong DB khác nhau -> Chống tra cứu bảng mã sẵn.
   - Work Factor: Làm chậm tốc độ băm mật khẩu -> Khiến hacker không thể dùng máy tính dò hàng tỷ mật khẩu (Brute-force).
Phần 2 - Sơ đồ luồng xác thực rút gọn
   - Khi người dùng bấm "Đăng nhập", dữ liệu sẽ chạy qua luồng sơ đồ ( ảnh )
   - 3 bước xử lý chính:
     + Tìm kiếm: CustomUserDetailsService xuống DB lấy thông tin user lên. 
     + Kiểm tra: BCryptPasswordEncoder so sánh mật khẩu vừa nhập với mật khẩu trong DB. 
     + Cấp quyền: Nếu đúng, Spring Security lưu các Roles (USER, ADMIN) của người dùng vào hệ thống để phân quyền truy cập.
Welcome to the DuAn-WebBanSach wiki!

Đề tài :  Ứng dụng web bán sách 
Người thực hiện :
- Họ và tên : Vũ Nguyễn Tuấn Khải mssv : 2251120216
- Họ và tên : Nguyền Tâm Hy mssv : 22H1120072

1. Mục tiêu đề tài : 
Phát triển website thương mại điện tử đơn giản cho bán sách với giỏ hàng và thanh toán mô phỏng, giúp sinh viên làm quen quy trình xây dựng website full-stack, bảo mật cơ bản và quy trình đặt hàng – xuất hóa đơn.

2. Vai trò
- Khách (Guest): duyệt, tìm kiếm, thêm vào giỏ.
- Người dùng (User): quản lý hồ sơ/địa chỉ, đặt hàng, xem lịch sử, đánh giá sách.
- Nhân viên (Staff): quản lý kho, xác nhận đơn.
- Quản trị (Admin): quản lý người dùng, danh mục, cấu hình.
- Hệ thống: gửi email thông báo (mock), tạo mã đơn, sinh hóa đơn, ghi log.

3.  Quy trình làm việc
- Duyệt & giỏ hàng: Khách → xem catalogue → thêm sách → giỏ hàng cập nhật tổng tiền.
- Đăng ký/đăng nhập: Email + mật khẩu (hash), xác thực session PHP (JWT tùy chọn).
- Thanh toán mô phỏng: User → chọn địa chỉ giao → chọn “Thanh toán giả lập (COD/MoMo-mock)” → tạo Order ở trạng thái Pending.
- Xử lý đơn: Staff → xác nhận → trừ tồn → chuyển Processing → giao hàng → Completed/Cancelled.
-  Đánh giá: Sau Completed, User có thể review/rate sách.
- Báo cáo: Admin xem dashboard: doanh thu giả lập, số đơn theo trạng thái, top sách.

4. Phạm vi và chức năng cơ bản
- Danh mục sách (theo thể loại, tác giả, NXB), tìm kiếm, lọc.
- Chi tiết sách (bìa, mô tả, giá, tồn kho, đánh giá sao).
- Giỏ hàng, cập nhật số lượng, mã giảm giá (giả lập).
- Đăng ký/đăng nhập, phân quyền (User/Staff/Admin).
- Đặt hàng & hiển thị hóa đơn (HTML/PDF), trạng thái đơn.
- Bảng điều khiển quản trị mini: CRUD sách, thể loại, xem thống kê đơn.

5. Công nghệ đề xuất
- Backend: PHP thuần (≥8.1), PDO MySQL.
- DB: MySQL.
- Frontend: PHP template + Bootstrap; có thể thêm JS.
- Auth: Session PHP (JWT chỉ nếu tách API).
- Email: SMTP giả lập/console (mailhog/phpmailer).
- Thanh toán: mô phỏng (không kết nối cổng thật).

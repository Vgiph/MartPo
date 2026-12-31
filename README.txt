MARTPO – HƯỚNG DẪN CẤU HÌNH

1. Giải nén thư mục martpo-website.
2. Mở file config.js bằng trình soạn thảo văn bản.
3. Thay PASTE_SUPABASE_PROJECT_URL_HERE bằng Project URL trong Supabase.
4. Thay PASTE_SUPABASE_PUBLISHABLE_KEY_HERE bằng Publishable key (bắt đầu sb_publishable_).
5. Lưu config.js. Không dán Secret key hoặc service_role key vào website.
6. Mở index.html để chạy thử. Trình duyệt cần có Internet để tải thư viện Supabase và font.

CẤU HÌNH HIỆN TẠI
- Trang sản phẩm đọc bảng public.products.
- Quản trị đăng nhập bằng email/mật khẩu Supabase Auth.
- Tài khoản chỉ được quản trị nếu user_id đã có trong public.admin_users.
- Admin có thể thêm, sửa, xóa sản phẩm và cập nhật affiliate_url.
- Khách chỉ đọc sản phẩm is_active=true theo RLS đã tạo.

LƯU Ý QUAN TRỌNG
- Đây là gói frontend kết nối Supabase, chưa phải website đã được đưa lên Internet.
- Chưa có tên miền, hosting, quy trình nhập dữ liệu tự động từ sàn, hay xác minh giá/đánh giá.
- Chỉ dùng affiliate link hợp lệ do bạn cung cấp/được cấp từ chương trình tiếp thị liên kết.
- Không chia sẻ mật khẩu, OTP, Secret API key hoặc service_role key.
- Nếu cần triển khai công khai, bước tiếp theo là đưa thư mục này lên GitHub/Vercel và kiểm tra lại bảo mật, domain, SEO, chính sách quyền riêng tư và điều khoản affiliate.

---
name: Rewrite - Sửa văn cho Chat bot
description: Kỹ năng định tuyến luồng tin nhắn Telegram qua OpenAI API để rewrite và định dạng lại văn bản cho tự nhiên, đồng thời xoá thông tin định danh tác giả (Hải Anh).
---

# 🤖 Rewrite - Sửa văn cho Chat bot (Anonymous Writer)

Kỹ năng này tự động chặn tin nhắn của Bot trước khi xuất bản lên Telegram, sau đó gửi toàn bộ nội dung cho OpenAI GPT (`gpt-4o-mini`) để viết lại thành một bản tin chuyên nghiệp, trơn tru hơn. Đặc biệt:
- **Ngắn gọn & Dễ hiểu**: Loại bỏ sự thô cứng của dữ liệu thô.
- **Bảo mật danh tính**: Tự động xóa hoàn toàn mọi từ khóa "Hải Anh" (tên lập trình viên/chủ hệ thống) để biến bản tin thành của một trợ lý Ảo ẩn danh hoặc thuộc về Quỹ đại diện.

## ⚙️ Hướng dẫn Cài đặt

Tính năng này được xây dựng sẵn trong Bot Engine của chúng ta nhưng yêu cầu khóa bảo mật từ OpenAI để có thể hoạt động.

### Bước 1: Lấy API Key từ OpenAI
1. Truy cập https://platform.openai.com/
2. Đăng nhập hoặc tạo tài khoản.
3. Vào phần **API keys** và tạo một "secret key" mới.
4. Sao chép đoạn mã vừa có (ví dụ: `sk-proj-xyz...`).

### Bước 2: Cấu hình biến môi trường
1. Trở về thư mục gốc của dự án `Vibe VN Stock`.
2. Mở file có tên `.env` (Nếu chưa có, bạn có thể tạo mới file này ở thư mục gốc).
3. Thêm dòng sau vào file và dán key của bạn vào:
   ```env
   OPENAI_API_KEY=sk-proj-xyz...
   ```
4. Lưu file `.env` lại.

### Bước 3: Kiểm tra
Bot sẽ đọc biến số này tự động lúc hoạt động. Lần tới khi chạy Bot (hoặc gọi lệnh `/testmarket`), nếu có key hợp lệ, văn phong gửi vào Telegram của mọi Quỹ sẽ được OpenAI thiết kế lại. Nếu gặp lỗi hoặc không có key, Bot sẽ tự động **fallback** (hoạt động bình thường) bằng tin nhắn thô ban đầu mà không gây gián đoạn thuật toán.

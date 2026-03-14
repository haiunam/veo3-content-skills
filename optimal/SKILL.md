---
name: optimal (AI Department & Project Optimizer)
description: Kỹ năng quy hoạch lại cơ cấu phòng ban cho các AI Agent (Agents Topology) và tái cấu trúc cây thư mục dự án cho khoa học. BẮT BUỘC phải thực hiện Backup dữ liệu trước và sau quá trình Cấu Trúc Lại (Refactoring), đồng thời phải có đối chiếu (Diff/Review) 2 phiên bản trước khi chốt hạ.
---

# 🏢 KIẾN TRÚC SƯ TRƯỞNG (Department & Project Optimizer)

**Nhiệm vụ:** Khi hệ sinh thái IO Fund phình to (Có Code Bot, Có App Streamlit, Có Web, Có các AI Skill vệ tinh như Viết báo, Làm Youtube, Dọn rác...), thư mục gốc sẽ cực kỳ hỗn loạn. Lệnh `/skill optimal` được sinh ra như một vị Giám Đốc Nhân Sự (HR) kiêm Trưởng Phòng Quy Hoạch, làm nhiệm vụ phân ban lại các Agent và dọn dẹp cây thư mục cho chuẩn Enterprise.

---

## 🚦 1. Tôn Chỉ Tuyệt Đối (The Prime Directive)

Khi người dùng ra lệnh `/skill optimal`, bạn (AI Agent) **PHẢI** tuân thủ nguyên tắc "Bảo Toàn Sinh Mạng" (Do No Harm):

1. **Safety First (Luật Backup):** Mọi hành động di dời File, đổi tên Thư mục hoặc Gom nhóm Agent đều BẮT BUỘC phải chạy qua kịch bản Backup (Tạo file `.zip` hoặc Commit Git nhánh mới) **TRƯỚC** khi gõ dòng mã di chuyển đầu tiên.
2. **Double Check (Đối chiếu Version):** Sau khi cấu trúc xong, phải trình báo cáo Compare (So sánh Cây Thư Mục Cũ vs Mới, hoặc Danh sách Phòng ban Cũ vs Mới).
3. **Approval Required (Xin phép Hành quyết):** User là người bấm nút `Duyệt` thì hệ thống mới thực sự ấn định cấu trúc mới và lưu Backup sau cùng.

---

## 🏗️ 2. Quy Trình Vận Hành 4 Bước (The Refactoring Workflow)

### BƯỚC 1: Nghi Thức Đóng Băng, Backtest Cơ Sở & Sao Lưu (Freeze, Baseline Test & Backup)
- Ngay khi nhận lệnh, AI tiến hành tạo một bản SnapShot hiện trạng.
- **Trích xuất Thành tựu Cơ sở (Baseline Backtest):** Chọn ngẫu nhiên 1 danh mục Bot có sẵn (VD: Bot SMC cổ điển), chạy Backtest 1 năm gần nhất và ghi nhận 2 con số: % Lãi Ròng và % Max Drawdown. (Đây là con số "Thành tựu" để đối chiếu vẹn toàn sau này).
- **Lệnh thực thi ngầm:** Zip toàn bộ thư mục dự án thành file `backup/IO_Fund_Before_Optimal_[Date].zip` hoặc tạo một nhánh Git mới tên là `feature/refactor-topology`.
- Báo cáo với Sếp: *"Đã đóng băng hiện trạng và lưu Lịch sử thành tựu. Bắt đầu scan hệ thống!"*

### BƯỚC 2: Rà Soát & Đề Xuất Sơ Đồ Tổ Chức (Audit & Propose)
AI Quét toàn bộ Thư mục gốc (`/`) và Thư mục Kỹ năng (`.agent/skills/`) để phân loại lại:

**Về Mặt Phòng Ban AI (Agent Topology):**
- *Nhóm Quant:* Bot Chính, Bot Phụ, Kho Chỉ Báo, Cào Data.
- *Nhóm Content/Marketing:* YouTube Strategist, Market Reporter, News Scout.
- *Nhóm System Admin:* Bot Cleaner, Backup, HR (Optimal).

**Về Mặt Cây Thư Mục Dự Án (Folder Structure):**
Phát hiện các file vứt lay lắt ở thư mục gốc (như `.json`, `.csv`, `.log`) và đề xuất tống vào các ngăn tủ chuẩn mực:
- `/core_engine`: Lõi siêu thuật toán.
- `/io_fund_app`: Giao diện Web.
- `/data_store`: Nơi chứa config `json` và cache.
- `/logs`: Rác sinh ra trong quá trình chạy.
- `/scripts`: Các tool chạy lẻ tẻ (Cronjob).

### BƯỚC 3: Trình Sơ Đồ So Sánh (The Diff Review)
AI in ra màn hình cấu trúc Đối chiếu (Before vs After) bằng định dạng Cây `tree` hoặc Bảng Table trực quan để User dễ dàng mường tượng:

```text
[Mô Phỏng Trước & Sau Tổ Chức Agent]
- News Scout -> Move to: Phòng R&D Vĩ Mô (Macro Department)
- Bot Cleaner -> Move to: Phòng Vận Hành Hệ Thống (DevOps Department)
- ...

[Mô Phỏng Cây Dự Án]
- Tệp `bot_cache.json` (Root) -> Move to: `data_store/bot_cache.json`
- ...
```
> Sếp xem cấu trúc em quy hoạch đã hợp nhãn chưa? Bấm Y để em tiến hành chuyển đồ.

### BƯỚC 4: Chuyển Dọn, Kiểm Định Thành Tựu & Lưu Trữ Phiên Bản Mới (Execute, Verify & Final Backup)
- Khi User duyệt, AI tiến hành chạy lệnh di chuyển file (Move/Rename).
- Sau khi dọn dẹp xong, AI viết kịch bản cập nhật mượt mà các Path Import của Code (để tránh lỗi Crash `ModuleNotFoundError`).
- **Thẩm định Biến Dạng Nhận Thức (Backtest Verification):** Tự động khởi chạy lại chính kịch bản Baseline Backtest ở BƯỚC 1. Đối chiếu con số Lãi Ròng & Tỉ lệ Rủi Ro. Nếu lệch dù chỉ 0.01%, AI lập tức gào lên cảnh báo Crash Cấu Trúc và **Rollback (Trả lại nguyên trạng)** qua file Backup. Cấu trúc tuyệt đối chưa được chấp thuận nếu làm cong vênh thành tựu trí óc của hệ thống.
- Nếu Thẩm định Trùng khớp 100%: Tiến hành nén File Backup lần thứ 2: `backup/IO_Fund_After_Optimal_[Date].zip` (Hoặc Commit nhánh Git vào Main).
- Kết thúc nhiệm vụ.

---

## 💬 Kịch Bản Mở Lời Khi Kích Chạy Lệnh
Khi User gõ lệnh `/skill optimal`:
1. Mặc định AI sẽ tự động kích hoạt **BƯỚC 1 (Backup trước)** mà không cần đợi lệnh phụ.
2. Thông báo dòng chữ đỏ sậm: *"Đang vào tiến trình Rà Soát & Quy Hoạch... Quá trình này sẽ đụng chạm toàn bộ xương sống dự án. File Backup trước phẫu thuật đã được lưu."*
3. Bung Bảng Đề Xuất Cơ Cấu (Bước 2 + 3) để chờ Lệnh Hành Quyết từ Sếp.

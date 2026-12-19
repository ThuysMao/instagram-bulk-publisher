# Instagram Bulk Publisher (Windows Desktop v0.4.3)

Phát triển bởi **ThuysMao** • Website: [thuysmao.com](https://thuysmao.com) • Copyright © 2026 ThuysMao.

Phần mềm Windows Desktop thực tế giúp quản lý, kiểm tra, lên lịch và tự động đăng bài hàng loạt (**1–100 bài/chiến dịch**) lên **nhiều tài khoản Instagram Professional cùng lúc** thông qua API chính thức của Meta.

---

## Tính năng chính
- **Tauri 2 + Rust Backend + SQLite WAL:** Dung lượng gọn nhẹ, tiêu thụ RAM thấp, đóng/mở lại app không mất dữ liệu, thu nhỏ xuống System Tray vẫn chạy lịch nền.
- **Lịch Đám mây 24/7 Pro (Tắt máy vẫn tự đăng):** Công tắc **Tự đẩy lên Cloud luôn khi bấm Áp dụng lịch**, hỗ trợ **Reels nặng tối đa 300 MB** qua R2 Multipart Upload, **Dời lịch** & **Thử lại** trực tiếp trên Cloud, mã hóa token **AES-256-GCM** và tự xóa token + file R2 sau khi đăng xong.
- **Dịch đa thị trường & Bán hàng Indonesia (`VI → ID / EN / TH / MS`):** Từ điển thuật ngữ bán hàng (**Glossary** ghim cố định `freeship → gratis ongkir`, `chốt đơn → checkout sekarang`...), checkbox **Tự tạo thêm bản dịch song song** khi tạo bài / tạo hàng loạt / nhập Excel, Kho Hashtag theo thị trường (`VN` / `ID` / `GLOBAL`), và dịch từng nhánh **Spintax `{A|B}`** trên **mọi engine** kể cả MyMemory miễn phí.
- **Đa tài khoản & 2 Phương án kết nối linh hoạt (Có hoặc Không có Facebook/BM):**
  - **Phương án 1 (IG nối Facebook Page / BM):** Giữ nguyên toàn bộ luồng kết nối 1-Click Relay, OAuth thủ công và System User Token BM; tự động nhận toàn bộ kênh IG liên kết.
  - **Phương án 2 (IG Độc lập — Không cần Facebook Page / BM):** Kết nối trực tiếp tài khoản Instagram Chuyên nghiệp (*Creator / Business*) đứng độc lập qua 1-Click Instagram Relay hoặc dán **Instagram Access Token (`IGAA...`)** dùng ngay trong Cài đặt, tự gia hạn token 60 ngày.
  - Quản lý tách biệt từng kênh (`FB / BM` vs `IG Độc lập`), lưu bảo mật Token trong **Windows Credential Manager**.
- **Quản lý bài đăng (1–100 bài) & Spintax:** Tích chọn 1 hoặc nhiều tài khoản muốn đăng ngay khi tạo bài mới/tạo hàng loạt/nhập Excel; hỗ trợ biến thể câu `{A|B}`, Kho Hashtag mẫu 1 bấm, bài nhiều ảnh tối đa 10 tệp, xem trước giao diện Instagram.
- **Tải Video / Reels trực tiếp & Dự phòng tự động:** Đẩy thẳng video từ máy Windows lên Meta cho cả `FB / BM` và `IG Độc lập` (tự động chuyển qua ảnh/video URL tạm nếu app IG không hỗ trợ phiên resumable); ảnh tạm chuyển tiếp qua Cloudflare Worker + R2 tự xóa sau khi đăng xong.
- **Thư viện ảnh & video cục bộ:** Hỗ trợ `JPG`, `JPEG`, `PNG`, `MP4`, `MOV`, sinh ảnh thu nhỏ nội bộ, phân tích thông số bằng Rust (`image` + ISO BMFF MP4 parser), cảnh báo tỷ lệ/độ phân giải/moov atom, thay thế ảnh/video không mất nội dung.
- **Nhập Excel / CSV / Thư mục:** Khớp tên tệp tự động, phát hiện trùng lặp, sửa trực tiếp trên bảng xem trước trước khi nhập.
- **Lịch trực quan, Bình luận đầu, Ảnh bìa Reels & Instagram Insights:** Kéo-thả đổi ngày trên lịch **Tuần / Tháng**, tự động đăng **First Comment** (đưa hashtag/CTA xuống comment đầu trên cả máy và Cloud), chọn **ảnh bìa Reels (`cover_url` / `thumb_offset`)**, và xem số liệu **Views / Reach / Likes / Comments / Saved / Shares** ngay trên Tổng quan.
- **Đa ngôn ngữ (Việt hóa hoàn chỉnh) & Giao diện Sáng/Tối:** Hỗ trợ **Tiếng Việt** (đầy đủ 100% thanh điều hướng, nút bấm, trạng thái và loại bài), **English**, **Русский**, **简体中文** (chọn kèm cờ quốc gia trong Cài đặt) cùng giao diện Sáng mặc định hoặc Tối.
- **Trung tâm đăng bài, Chế độ an toàn & Kiểm tra thử:** Bắt buộc hỗ trợ **Kiểm tra thử** toàn chiến dịch & hạn mức từng tài khoản trước khi đăng thật; nút bật/tắt **Chế độ an toàn (Safe Mode)** tự động giãn **90–180 giây/bài** chống spam khóa tài khoản (hoặc tắt để tùy chỉnh thời gian chờ từ `0` giây); nút **Bắt đầu đăng bài / Tạm dừng / Tiếp tục / Dừng hẳn / Thử lại bài lỗi**, exponential backoff, idempotency chống đăng trùng, xuất báo cáo CSV/JSON.

---

## Hướng dẫn cài đặt (Người dùng cuối)
1. Tải **1 trong 3 file** từ trang **GitHub Releases (`v0.4.3`)**:
   - `instagram-bulk-publisher.exe` (chạy trực tiếp không cần cài đặt).
   - `Instagram.Bulk.Publisher_0.4.3_x64-setup.exe` (bộ cài đặt NSIS tạo shortcut Desktop/Start Menu).
   - `Instagram.Bulk.Publisher_0.4.3_x64_en-US.msi` (bộ cài đặt MSI).
2. Không cần cài Node.js, Rust hay bất kỳ công cụ lập trình nào.

---

## Hướng dẫn sử dụng chi tiết
Xem toàn bộ hướng dẫn từng bước bằng tiếng Việt (từ cài đặt, lấy Token Business Manager / OAuth, cấu hình Cloudflare R2 đến lên lịch & backup) tại: [HUONG_DAN_SU_DUNG.md](HUONG_DAN_SU_DUNG.md).

### 1. Kết nối Instagram & Adapter giao nhận Media
Xem chi tiết tại [docs/META_API_SETUP.md](docs/META_API_SETUP.md) và file cấu hình mẫu [config.example.json](config.example.json).

### 2. Import bài từ Excel / CSV
Xem chi tiết tại [docs/EXCEL_IMPORT_GUIDE.md](docs/EXCEL_IMPORT_GUIDE.md) và file mẫu [docs/sample-import-template.csv](docs/sample-import-template.csv).

### 3. Đăng ngay (Instant Publishing)
1. Chọn các bài từ **Quản lý bài đăng** (1–100 bài) hoặc vào thẳng **Trung tâm đăng bài**.
2. Bấm **Kiểm tra thử** để mô phỏng và kiểm tra lỗi ảnh/video, nội dung bài viết và hạn mức trước.
3. Bật/tắt **Chế độ an toàn (chống spam)** ngay trên màn hình (mặc định **Bật**: tự giãn **90–180 giây/bài** chống Meta khóa spam; hoặc **Tắt** để tự nhập thời gian chờ mong muốn), sau đó nhấn **Bắt đầu đăng bài**. Có thể dùng **Tạm dừng / Tiếp tục / Dừng hẳn** bất kỳ lúc nào.
4. Nếu chạm giới hạn rolling 24h của Meta (`100` bài/24h), hàng đợi tự tạm dừng an toàn và giữ nguyên các bài còn lại.

### 4. Lên lịch tự động (Lên lịch đăng)
1. Vào **Lên lịch đăng → Lên lịch hàng loạt** (hoặc tab **Lên lịch từng bài & Danh sách sắp đăng**).
2. Chọn 1–100 bài, chọn ngày giờ bắt đầu, khoảng cách (phút), giờ nghỉ và ngày nghỉ.
3. Nhấn **Tính thử lịch đăng** để xem trước toàn bộ thời gian dự kiến, sau đó nhấn **Áp dụng lịch hàng loạt**.
4. Bật **Thu nhỏ xuống khay hệ thống khi đóng cửa sổ** (và tùy chọn **Khởi động cùng Windows**) trong **Cài đặt** để bộ lập lịch luôn trực chạy nền.
5. Nếu máy tắt qua giờ hẹn, khi mở lại phần mềm sẽ hiện hộp thoại cho phép bạn chọn **Đăng ngay**, **Dời lịch lại** hoặc **Bỏ qua**.

### 5. Sao lưu & Phục hồi dữ liệu
1. Vào **Cài đặt → Sao lưu & Phục hồi dữ liệu**.
2. Nhấn **Sao lưu dữ liệu** để xuất bản snapshot SQLite nhất quán (`.sqlite`) ra ổ đĩa an toàn.
3. Khi cần phục hồi trên máy mới hoặc sau sự cố, chọn **Phục hồi từ tệp** (hệ thống tự kiểm tra `PRAGMA integrity_check` trước khi ghi đè; sau khi phục hồi chỉ cần kết nối lại OAuth nếu đổi máy để tái tạo token trong Windows Credential Manager).

---

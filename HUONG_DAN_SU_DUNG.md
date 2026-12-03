# HƯỚNG DẪN SỬ DỤNG — INSTAGRAM BULK PUBLISHER (v0.3.4)

**Phát triển bởi:** ThuysMao ([thuysmao.com](https://thuysmao.com)) • Copyright © 2026 ThuysMao. All rights reserved.

**Instagram Bulk Publisher** giúp bạn quản lý, kiểm tra thông số, lên lịch và đăng hàng loạt **1–100 bài viết** (Ảnh đơn, Video Reels, Carousel nhiều ảnh/video) lên **nhiều tài khoản Instagram Professional cùng lúc** qua **API chính thức của Meta**.

> **Mới ở phiên bản v0.3.4:**
> - **Đa ngôn ngữ (Tiếng Việt / English / Русский / 简体中文):** Chọn trực tiếp trong **Settings → Giao diện, Ngôn ngữ & Tùy chọn** (hiển thị kèm cờ từng quốc gia bên trái) để chuyển đổi toàn bộ giao diện tức thì.
> - **Chế độ an toàn (Safe Mode) bật/tắt ngay khi đăng bài:** Mặc định **BẬT** — tự động giãn cách ngẫu nhiên **90–180 giây** giữa các bài viết để mô phỏng thao tác tự nhiên, tránh Meta quét spam gây khóa/hạn chế tài khoản. Khi **TẮT**, bạn có thể tự chỉnh thời gian delay tối thiểu/tối đa (từ `0` giây trở lên) ngay trong **Publishing Center** hoặc **Settings**.
> - **Giao diện Sáng mặc định & Nút chuyển Sáng / Tối:** Giao diện mặc định sáng rõ thân thiện với Marketer; có thể đổi qua lại **Sáng / Tối** ngay trong **Settings → Giao diện & Tùy chọn vận hành**.
> - **Đăng nhập & Quản lý nhiều tài khoản Instagram cùng lúc:** Bấm **+ Thêm tài khoản Facebook / Instagram** để nối thêm nhiều kênh. Nếu 1 nick Facebook quản lý nhiều Page/Instagram, phần mềm tự nhận toàn bộ kênh đó trong 1 lần bấm.
> - **Tích chọn tài khoản muốn đăng cho từng bài:** Khi tạo bài mới, tạo hàng loạt 1–100 bài hoặc Import Excel/CSV, chỉ cần tích vào những tài khoản muốn đăng bài đó (có lọc theo tài khoản và hiển thị nhãn `@username`).
> - **Upload Video / Reels trực tiếp từ máy tính** (`rupload.facebook.com`): File video `.mp4`/`.mov` được đẩy thẳng từ Windows lên Meta, không tốn băng thông server trung gian.
> - **Spintax `{Câu A|Câu B}` & Kho Hashtag mẫu:** Tự động xoay vòng caption khác nhau giữa các bài & các tài khoản, chèn bộ `#hashtag` chỉ bằng 1 bấm.

---

## Phần 1: Chuẩn bị tài khoản Instagram trước khi dùng

1. Mở ứng dụng Instagram trên điện thoại → **Chuyển sang Tài khoản Chuyên nghiệp (Professional: Business hoặc Creator)**.
2. Đảm bảo tài khoản Instagram đã được **liên kết với 1 Trang Facebook (Facebook Page)** mà bạn có quyền quản lý.

---

## Phần 2: Đăng nhập 1 hoặc nhiều tài khoản Instagram (Chỉ 1 bấm)

1. Mở phần mềm **Instagram Bulk Publisher**.
2. Ngay tại **Dashboard** (hoặc vào **Settings → Đăng nhập nhanh**), bấm nút **Đăng nhập bằng Facebook / Instagram**.
3. Trình duyệt mở ra → đăng nhập tài khoản Facebook của bạn và tích chọn các Trang / Tài khoản Instagram muốn cấp quyền → quay lại phần mềm sẽ thấy tất cả kênh đã kết nối (`@username • CONNECTED`) xuất hiện trong danh sách.
4. **Muốn thêm nhiều tài khoản Instagram nữa?**
   - Bấm nút **+ Thêm tài khoản Facebook / Instagram** trong Dashboard hoặc Settings.
   - *(Mẹo: Nếu tài khoản Instagram mới nằm ở một nick Facebook khác, hãy chuyển sang nick Facebook đó trên trình duyệt trước khi bấm nút Thêm).* Phần mềm giữ nguyên các tài khoản cũ và kiểm tra/ngắt kết nối riêng từng kênh.
5. Công tắc **Upload Video / Reels trực tiếp từ máy tính** và **Tự động xóa ảnh tạm sau khi đăng** đều đã được bật sẵn — bạn có thể sang ngay **Post Manager** để tạo bài!

> **Lưu ý:** Toàn bộ ảnh gốc, video gốc và database chiến dịch nằm 100% trên máy Windows của bạn. Token truy cập được mã hóa an toàn trong **Windows Credential Manager**. Ảnh tạm chuyển tiếp để Meta tải về sẽ tự động bị xóa ngay sau khi đăng xong.

---

## Phần 3: Tùy chỉnh Relay Server / Self-Host (Chỉ dành cho Admin / Kỹ thuật)

Phần mềm đã tích hợp sẵn Relay Server mặc định. Nếu là admin muốn đổi sang một Cloudflare Worker khác do bạn tự host tự vận hành:
1. Mở **Settings** → bấm mở rộng mục **Cài đặt nâng cao (Dành cho Kỹ thuật / Self-Host)**.
2. Trong mục **2. Tùy chỉnh Relay Server / S3 / Cloudflare R2 / Custom HTTPS**, sửa **Địa chỉ Relay Server (HTTPS)** thành URL Worker mới của bạn (hoặc dán API Key nếu có) rồi bấm **Lưu cài đặt nâng cao**.

*(Chỉ dùng khi bạn tự triển khai Relay Server riêng; người dùng thông thường không cần chỉnh mục này.)*

---

## Phần 4: Chế độ Nâng cao (Dành cho Kỹ thuật / Business Manager Token / R2 riêng)

Nếu không muốn dùng Relay Worker mà muốn kết nối trực tiếp từ app `.exe`:

1. Vào **Settings** → bấm mở rộng mục **Cài đặt nâng cao (Dành cho Kỹ thuật / Self-Host)**.
2. **Cách lấy Token BM (Không cần HTTPS Redirect URI, không bao giờ hết hạn):**
   - Trong [Meta Business Settings](https://business.facebook.com/settings) → **Người dùng → Người dùng hệ thống** → chọn hoặc tạo System User (Quản trị viên).
   - Bấm **Chỉ định tài sản** → cấp quyền toàn bộ cho **Meta App**, **Trang Facebook**, và **Tài khoản Instagram**.
   - Bấm **Tạo mã truy cập mới** → chọn App → tích chọn tối thiểu 4 quyền:
     `instagram_basic`, `instagram_content_publish`, `pages_show_list`, `pages_read_engagement`.
   - Dán Token vừa tạo vào ô **System User Access Token (Business Manager)** và điền **Meta App ID** → bấm **Kết nối bằng Token BM**.
3. **Media cho ảnh / Video:**
   - Nếu bạn **chỉ đăng Video / Reels**: Chọn chế độ **Chỉ đăng Video/Reels trực tiếp (Không cần Server lưu ảnh)** trong Settings, không cần Cloudflare R2!
   - Nếu có **đăng Ảnh hoặc Carousel chứa ảnh**: Trong mục Cài đặt nâng cao, chọn **S3 Compatible / Cloudflare R2 riêng** (hoặc **Custom HTTPS PUT**) và điền thông số bucket của bạn.

---

## Phần 5: Soạn bài, Spintax & Kho Hashtag mẫu cho Marketer

### 1. Tạo Kho Hashtag mẫu (Làm 1 lần dùng mãi)
- Vào **Settings → Kho Hashtag mẫu**.
- Thêm các nhóm hashtag hay dùng (ví dụ: *Bán hàng*, *Reels Viral*, *Mỹ phẩm*, *Flash Sale*).
- Từ nay khi tạo bài đơn, tạo hàng loạt hay sửa bài, chỉ cần bấm nút **`+ Tên nhóm`** ngay dưới ô Hashtags để chèn tự động không lo trùng tag.

### 2. Tạo bài đơn / Carousel (Chọn thẳng từ máy tính & tích chọn tài khoản)
- Vào **Post Manager → + Tạo bài mới**.
- **Tích chọn 1 hoặc nhiều tài khoản Instagram** ở mục *Tích tài khoản Instagram muốn đăng* (ví dụ tích cùng lúc `@shop_a` và `@shop_b`).
- Bấm **Chọn file từ máy** để chọn **1 ảnh**, **1 video**, hoặc **2–10 ảnh/video** (tự động thành Carousel) ngay trên ổ cứng Windows.
- Phần mềm tự kiểm tra định dạng chuẩn Instagram:
  - Ảnh: khuyến nghị `JPG` (≤ 8 MB, rộng 320–1440 px, tỷ lệ 4:5 đến 1.91:1). Ảnh `.png` sẽ tự chuyển sang `.jpg` tạm khi đăng.
  - Video / Reels: `.mp4` / `.mov` (H.264/AAC, 3 giây – 15 phút, ≤ 300 MB).

### 3. Tạo hàng loạt 1–100 bài kết hợp Spintax & đa tài khoản
- Vào **Post Manager → Thêm nhiều bài cùng lúc**.
- Tích chọn các tài khoản Instagram mục tiêu (`Chọn tất cả` hoặc tích riêng từng kênh).
- Bấm **Chọn file từ máy** để chọn đồng loạt tối đa 100 ảnh/video từ máy tính.
- Nhập **Caption mẫu**, phần mềm hỗ trợ đồng thời 2 cú pháp thông minh:
  - `{index}`: Tự đánh số thứ tự `1`, `2`, `3`... theo từng bài.
  - **Spintax `{Tùy chọn A|Tùy chọn B|Tùy chọn C}`** *(hỗ trợ lồng nhau)*: Phần mềm tự xoay vòng tổ hợp câu chữ khác nhau cho từng bài và từng tài khoản.
  - Ví dụ: `{Xin chào|Hello cả nhà}, {săn sale ngay|đặt hàng hôm nay} - Mẫu #{index} {cực hot|giá tốt}!`

### 4. Hoặc Import từ Excel / CSV
- Vào **Post Manager → Import Excel / CSV** → tích chọn các tài khoản muốn đăng → chọn file `.xlsx` hoặc `.csv` (cột `STT | MEDIA | CAPTION | TYPE | SCHEDULE`) kèm thư mục chứa media gốc. Phần mềm tự ghép file đệ quy, phát hiện bài trùng (`content_fingerprint`) và cho phép sửa trực tiếp trước khi lưu.

---

## Phần 6: Kiểm tra (Dry Run) → Đăng ngay hoặc Hẹn lịch tự động

### 1. Luôn chạy Dry Run trước khi đăng thật
- Chọn các bài viết ở **Post Manager** → bấm **Gửi tới Trung tâm đăng** (hoặc mở **Publishing Center**).
- Bấm **CHẠY DRY RUN** để phần mềm kiểm tra miễn phí toàn bộ: kết nối tài khoản, hạn mức còn lại trong 24 giờ (`content_publishing_limit`), file có tồn tại/hợp lệ hay không, độ dài caption (≤ 2.200 ký tự), hashtag (≤ 30), và kiểm tra Adapter (nếu đăng Video/Reels bằng Facebook/Relay/BM sẽ **không báo lỗi thiếu R2**).

### 2. Đăng ngay (Instant Batch) & Chế độ an toàn (Safe Mode)
- Bật/tắt công tắc **Chế độ an toàn (Safe Mode)** ngay ở bảng điều khiển **Publishing Center** (hoặc trong **Settings → Giao diện & Tùy chọn vận hành**):
  - **Khi BẬT (khuyên dùng):** Phần mềm tự nghỉ ngẫu nhiên **90–180 giây** giữa mỗi bài để bảo vệ tài khoản khỏi bị Meta đánh dấu spam.
  - **Khi TẮT:** Bạn tự nhập **Delay tối thiểu / tối đa (giây)** hoặc bấm chọn nhanh (`0s (Không delay)`, `15–30s`, `30–75s`) rồi bấm **Áp dụng delay**.
- Khi Dry Run báo **Đạt chuẩn**, bấm **START PUBLISHING**.
- Bạn có thể bấm **PAUSE**, **RESUME**, **STOP**, hoặc **RETRY FAILED POSTS** bất kỳ lúc nào.
- Nếu chạm giới hạn rolling 24h của Meta (`2207042`), phần mềm tự tạm dừng an toàn và không làm mất bài còn lại.
- Bấm **Xuất CSV** hoặc **Xuất JSON** để lưu báo cáo kết quả kèm link & Instagram Media ID.

### 3. Hẹn lịch tự động (Scheduler)
- Vào **Scheduler**:
  - **Lên lịch từng bài:** Đặt ngày giờ riêng cho từng bài.
  - **Lên lịch hàng loạt (1–100 bài):** Đặt thời điểm bắt đầu, giãn cách (ví dụ 30 phút/bài), khung giờ nghỉ ban đêm (ví dụ `22:00 → 07:00`), ngày nghỉ trong tuần → bấm **Tính thử lịch đăng** → **Áp dụng lịch hàng loạt**.
- Bật **Thu nhỏ xuống System Tray khi đóng cửa sổ** (và **Khởi động cùng Windows** nếu muốn) trong **Settings → Tùy chọn vận hành & Windows** để phần mềm chạy ngầm đúng lịch.
- Nếu máy tắt qua giờ hẹn, khi bật lại phần mềm sẽ hiện hộp thoại **Xử lý bài quá hạn** để bạn chọn **Đăng ngay**, **Dời lịch**, hoặc **Bỏ qua**.

---

## Phần 7: Sao lưu & Phục hồi dữ liệu

- Vào **Settings → Sao lưu & Phục hồi SQLite** → bấm **Sao lưu Database** để lưu file `.sqlite` dự phòng (chứa toàn bộ bài đăng, chiến dịch, kho hashtag, lịch đăng và log).
- Bấm **Phục hồi từ file** khi muốn khôi phục lại dữ liệu cũ *(lưu ý: vì Token bảo mật nằm trong Windows Credential Manager, nếu đổi máy Windows mới bạn chỉ cần đăng nhập lại 1 lần trong Settings)*.

---

**Copyright © 2026 ThuysMao** • Website: [thuysmao.com](https://thuysmao.com)

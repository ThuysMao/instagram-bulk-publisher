# HƯỚNG DẪN SỬ DỤNG — INSTAGRAM BULK PUBLISHER (v0.3.5)

**Phát triển bởi:** ThuysMao ([thuysmao.com](https://thuysmao.com)) • Copyright © 2026 ThuysMao. All rights reserved.

**Instagram Bulk Publisher** giúp bạn quản lý, kiểm tra thông số, lên lịch và đăng hàng loạt **1–100 bài viết** (Ảnh đơn, Video ngắn, Nhiều ảnh/video) lên **nhiều tài khoản Instagram Professional cùng lúc** qua **API chính thức của Meta**.

> **Mới ở phiên bản v0.3.5:**
> - **Việt hóa hoàn chỉnh 100% giao diện Tiếng Việt:** Chuyển toàn bộ thanh điều hướng (**Tổng quan**, **Quản lý bài đăng**, **Thư viện ảnh & video**, **Lên lịch đăng**, **Trung tâm đăng bài**, **Cài đặt**), các nút điều khiển (**Kiểm tra thử**, **Bắt đầu đăng bài**, **Tạm dừng**, **Tiếp tục**, **Dừng hẳn**), trạng thái bài/tài khoản (`Đã đăng`, `Đã lên lịch`, `Đã kết nối`, `Đang rảnh`) và loại bài (`Ảnh đơn`, `Video ngắn`, `Nhiều ảnh/video`) sang tiếng Việt tự nhiên.
> - **Đa ngôn ngữ (Tiếng Việt / English / Русский / 简体中文):** Chọn trực tiếp trong **Cài đặt → Giao diện & Tùy chọn vận hành** (hiển thị kèm cờ từng quốc gia bên trái) để chuyển đổi toàn bộ giao diện tức thì.
> - **Chế độ an toàn (chống spam) bật/tắt ngay khi đăng bài:** Mặc định **BẬT** — tự động giãn cách ngẫu nhiên **90–180 giây** giữa các bài viết để mô phỏng thao tác tự nhiên, tránh Meta quét spam gây khóa/hạn chế tài khoản. Khi **TẮT**, bạn có thể tự chỉnh thời gian chờ tối thiểu/tối đa (từ `0` giây trở lên) ngay trong **Trung tâm đăng bài** hoặc **Cài đặt**.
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
2. Ngay tại **Tổng quan** (hoặc vào **Cài đặt → Đăng nhập nhanh 1-Click**), bấm nút **Đăng nhập bằng Facebook / Instagram**.
3. Trình duyệt mở ra → đăng nhập tài khoản Facebook của bạn và tích chọn các Trang / Tài khoản Instagram muốn cấp quyền → quay lại phần mềm sẽ thấy tất cả kênh đã kết nối (`@username • Đã kết nối`) xuất hiện trong danh sách.
4. **Muốn thêm nhiều tài khoản Instagram nữa?**
   - Bấm nút **+ Thêm tài khoản Facebook / Instagram** trong Tổng quan hoặc Cài đặt.
   - *(Mẹo: Nếu tài khoản Instagram mới nằm ở một nick Facebook khác, hãy chuyển sang nick Facebook đó trên trình duyệt trước khi bấm nút Thêm).* Phần mềm giữ nguyên các tài khoản cũ và kiểm tra/ngắt kết nối riêng từng kênh.
5. Công tắc **Tải Video / Reels trực tiếp từ máy tính** và **Tự động xóa ảnh tạm sau khi đăng** đều đã được bật sẵn — bạn có thể sang ngay **Quản lý bài đăng** để tạo bài!

> **Lưu ý:** Toàn bộ ảnh gốc, video gốc và database chiến dịch nằm 100% trên máy Windows của bạn. Token truy cập được mã hóa an toàn trong **Windows Credential Manager**. Ảnh tạm chuyển tiếp để Meta tải về sẽ tự động bị xóa ngay sau khi đăng xong.

---

## Phần 3: Tùy chỉnh Relay Server / Self-Host (Chỉ dành cho Admin / Kỹ thuật)

Phần mềm đã tích hợp sẵn Relay Server mặc định. Nếu là admin muốn đổi sang một Cloudflare Worker khác do bạn tự host tự vận hành:
1. Mở **Cài đặt** → bấm mở rộng mục **Cài đặt nâng cao (Dành cho Kỹ thuật / Tự vận hành)**.
2. Trong mục **2. Tùy chỉnh máy chủ trung chuyển / S3 / Cloudflare R2 / HTTPS riêng**, sửa **Địa chỉ máy chủ trung chuyển (HTTPS)** thành URL Worker mới của bạn (hoặc dán khóa API nếu có) rồi bấm **Lưu cài đặt nâng cao**.

*(Chỉ dùng khi bạn tự triển khai Máy chủ trung chuyển riêng; người dùng thông thường không cần chỉnh mục này.)*

---

## Phần 4: Chế độ Nâng cao (Dành cho Kỹ thuật / Business Manager Token / R2 riêng)

Nếu không muốn dùng Relay Worker mà muốn kết nối trực tiếp từ app `.exe`:

1. Vào **Cài đặt** → bấm mở rộng mục **Cài đặt nâng cao (Dành cho Kỹ thuật / Tự vận hành)**.
2. **Cách lấy Token BM (Không cần HTTPS Redirect URI, không bao giờ hết hạn):**
   - Trong [Meta Business Settings](https://business.facebook.com/settings) → **Người dùng → Người dùng hệ thống** → chọn hoặc tạo System User (Quản trị viên).
   - Bấm **Chỉ định tài sản** → cấp quyền toàn bộ cho **Meta App**, **Trang Facebook**, và **Tài khoản Instagram**.
   - Bấm **Tạo mã truy cập mới** → chọn App → tích chọn tối thiểu 4 quyền:
     `instagram_basic`, `instagram_content_publish`, `pages_show_list`, `pages_read_engagement`.
   - Dán Token vừa tạo vào ô **System User Access Token (Business Manager)** và điền **Meta App ID** → bấm **Kết nối bằng Token BM**.
3. **Media cho ảnh / Video:**
   - Nếu bạn **chỉ đăng Video / Reels**: Chọn chế độ **Chỉ đăng Video/Reels trực tiếp (Không cần máy chủ ảnh)** trong Cài đặt, không cần Cloudflare R2!
   - Nếu có **đăng Ảnh hoặc Bài nhiều ảnh/video**: Trong mục Cài đặt nâng cao, chọn **Tự dùng Cloudflare R2 / S3 riêng** (hoặc **Tự nhập máy chủ HTTPS PUT / WebDAV**) và điền thông số bucket của bạn.

---

## Phần 5: Soạn bài, Spintax & Kho Hashtag mẫu cho Marketer

### 1. Tạo Kho Hashtag mẫu (Làm 1 lần dùng mãi)
- Vào **Cài đặt → Kho Hashtag mẫu (Chèn 1 bấm khi tạo bài)**.
- Thêm các nhóm hashtag hay dùng (ví dụ: *Bán hàng*, *Reels Viral*, *Mỹ phẩm*, *Flash Sale*).
- Từ nay khi tạo bài đơn, tạo hàng loạt hay sửa bài, chỉ cần bấm nút **`+ Tên nhóm`** ngay dưới ô Thẻ hashtag để chèn tự động không lo trùng thẻ.

### 2. Tạo bài đơn / Nhiều ảnh (Chọn thẳng từ máy tính & tích chọn tài khoản)
- Vào **Quản lý bài đăng → Tạo bài đăng mới**.
- **Tích chọn 1 hoặc nhiều tài khoản Instagram** ở mục *Chọn tài khoản Instagram đăng bài* (ví dụ tích cùng lúc `@shop_a` và `@shop_b`).
- Bấm **Chọn tệp từ máy** để chọn **1 ảnh**, **1 video**, hoặc **2–10 ảnh/video** (tự động thành bài nhiều ảnh) ngay trên ổ cứng Windows.
- Phần mềm tự kiểm tra định dạng chuẩn Instagram:
  - Ảnh: khuyến nghị `JPG` (≤ 8 MB, rộng 320–1440 px, tỷ lệ 4:5 đến 1.91:1). Ảnh `.png` sẽ tự chuyển sang `.jpg` tạm khi đăng.
  - Video / Reels: `.mp4` / `.mov` (H.264/AAC, 3 giây – 15 phút, ≤ 300 MB).

### 3. Tạo hàng loạt 1–100 bài kết hợp mẫu câu biến thể & đa tài khoản
- Vào **Quản lý bài đăng → Thêm nhiều bài cùng lúc**.
- Tích chọn các tài khoản Instagram mục tiêu (`Chọn tất cả` hoặc tích riêng từng kênh).
- Bấm **Chọn tệp từ máy** để chọn đồng loạt tối đa 100 ảnh/video từ máy tính.
- Nhập **Nội dung mẫu**, phần mềm hỗ trợ đồng thời 2 cú pháp thông minh:
  - `{index}`: Tự đánh số thứ tự `1`, `2`, `3`... theo từng bài.
  - **Biến thể `{Tùy chọn A|Tùy chọn B|Tùy chọn C}`** *(hỗ trợ lồng nhau)*: Phần mềm tự xoay vòng tổ hợp câu chữ khác nhau cho từng bài và từng tài khoản.
  - Ví dụ: `{Xin chào|Hello cả nhà}, {săn sale ngay|đặt hàng hôm nay} - Mẫu #{index} {cực hot|giá tốt}!`

### 4. Hoặc Nhập từ Excel / CSV
- Vào **Quản lý bài đăng → Nhập từ Excel / CSV** → tích chọn các tài khoản muốn đăng → chọn tệp `.xlsx` hoặc `.csv` (cột `STT | MEDIA | CAPTION | TYPE | SCHEDULE`) kèm thư mục chứa tệp media gốc. Phần mềm tự ghép tệp đệ quy, phát hiện bài trùng (`content_fingerprint`) và cho phép sửa trực tiếp trước khi lưu.

---

## Phần 6: Kiểm tra thử → Đăng ngay hoặc Hẹn lịch tự động

### 1. Luôn chạy Kiểm tra thử trước khi đăng thật
- Chọn các bài viết ở **Quản lý bài đăng** → bấm **Chuyển sang Trung tâm đăng bài** (hoặc mở **Trung tâm đăng bài**).
- Bấm **Kiểm tra thử** để phần mềm kiểm tra miễn phí toàn bộ: kết nối tài khoản, hạn mức còn lại trong 24 giờ (`content_publishing_limit`), tệp có tồn tại/hợp lệ hay không, độ dài nội dung (≤ 2.200 ký tự), hashtag (≤ 30), và kiểm tra máy chủ trung chuyển (nếu đăng Video/Reels bằng Facebook/Relay/BM sẽ **không báo lỗi thiếu R2**).

### 2. Đăng ngay (Hàng loạt) & Chế độ an toàn (chống spam)
- Bật/tắt công tắc **Chế độ an toàn (chống spam)** ngay ở bảng điều khiển **Trung tâm đăng bài** (hoặc trong **Cài đặt → Giao diện & Tùy chọn vận hành**):
  - **Khi BẬT (khuyên dùng):** Phần mềm tự nghỉ ngẫu nhiên **90–180 giây** giữa mỗi bài để bảo vệ tài khoản khỏi bị Meta đánh dấu spam.
  - **Khi TẮT:** Bạn tự nhập **Thời gian chờ tối thiểu / tối đa (giây)** hoặc bấm chọn nhanh (`0 giây (Không chờ)`, `15–30s`, `30–75s`) rồi bấm **Áp dụng**.
- Khi Kiểm tra thử báo **Sẵn sàng**, bấm **Bắt đầu đăng bài**.
- Bạn có thể bấm **Tạm dừng**, **Tiếp tục**, **Dừng hẳn**, hoặc **Thử lại bài lỗi** bất kỳ lúc nào.
- Nếu chạm giới hạn rolling 24h của Meta (`2207042`), phần mềm tự tạm dừng an toàn và không làm mất bài còn lại.
- Bấm **Xuất CSV** hoặc **Xuất JSON** để lưu báo cáo kết quả kèm liên kết & Instagram Media ID.

### 3. Hẹn lịch tự động (Lên lịch đăng)
- Vào **Lên lịch đăng**:
  - **Lên lịch từng bài:** Đặt ngày giờ riêng cho từng bài.
  - **Lên lịch hàng loạt (1–100 bài):** Đặt thời điểm bắt đầu, giãn cách (ví dụ 30 phút/bài), khung giờ nghỉ ban đêm (ví dụ `22:00 → 07:00`), ngày nghỉ trong tuần → bấm **Tính thử lịch đăng** → **Áp dụng lịch hàng loạt**.
- Bật **Thu nhỏ xuống khay hệ thống khi đóng cửa sổ** (và **Khởi động cùng Windows** nếu muốn) trong **Cài đặt → Giao diện & Tùy chọn vận hành** để phần mềm chạy ngầm đúng lịch.
- Nếu máy tắt qua giờ hẹn, khi bật lại phần mềm sẽ hiện hộp thoại **Xử lý bài đăng quá hạn** để bạn chọn **Đăng ngay**, **Dời lịch**, hoặc **Bỏ qua**.

---

## Phần 7: Sao lưu & Phục hồi dữ liệu

- Vào **Cài đặt → Sao lưu & Phục hồi dữ liệu** → bấm **Sao lưu dữ liệu** để lưu tệp `.sqlite` dự phòng (chứa toàn bộ bài đăng, chiến dịch, kho hashtag, lịch đăng và nhật ký).
- Bấm **Phục hồi từ tệp** khi muốn khôi phục lại dữ liệu cũ *(lưu ý: vì Token bảo mật nằm trong Windows Credential Manager, nếu đổi máy Windows mới bạn chỉ cần đăng nhập lại 1 lần trong Cài đặt)*.

---

**Copyright © 2026 ThuysMao** • Website: [thuysmao.com](https://thuysmao.com)

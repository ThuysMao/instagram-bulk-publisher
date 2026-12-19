# HƯỚNG DẪN SỬ DỤNG — INSTAGRAM BULK PUBLISHER (v0.4.6)

**Phát triển bởi:** ThuysMao ([thuysmao.com](https://thuysmao.com)) • Copyright © 2026 ThuysMao. All rights reserved.

**Instagram Bulk Publisher** giúp bạn quản lý, kiểm tra thông số, lên lịch và đăng hàng loạt **1–100 bài viết** (Ảnh đơn, Video ngắn, Nhiều ảnh/video) lên **nhiều tài khoản Instagram Professional cùng lúc** qua **API chính thức của Meta**.

> **Mới ở phiên bản v0.4.6:**
> - **Tối ưu giao diện co giãn (Responsive 1024px → 1920px+):** Căn giữa cân đối mọi trang khi phóng to toàn màn hình; tự co giãn `Sidebar`, `TopBar`, `Tabs`, hộp thoại, thanh lọc, lưới KPI và **Lịch trực quan** để không bị chèn ép khi thu nhỏ cửa sổ.
>
> **Tính năng từ v0.4.5:**
> - **Tạm bỏ kiểm tra & hiển thị hạn mức `X/100` trong ứng dụng:** Chỉ giữ giới hạn **100 bài/chiến dịch**, bỏ chặn trước & cảnh báo quota 24h cục bộ và ẩn nhãn `Hạn mức: X/100` trên mọi màn hình (nếu máy chủ Meta trả lỗi `2207042`, app vẫn báo rõ lỗi gốc từ Meta).
> - **Sửa hiển thị badge `FB / BM` trên Tổng quan** luôn nằm gọn trên 1 dòng.
>
> **Tính năng từ v0.4.4:**
> - **Nhóm / Thẻ tài khoản (`Account Groups`):** Gom nhóm tài khoản theo thị trường trong **Cài đặt** để tích chọn cả nhóm 1 bấm khi tạo bài hoặc nhập Excel.
> - **Tự báo có phiên bản mới (In-app Update Checker):** Kiểm tra bản phát hành mới nhất trên GitHub Releases khi mở app và hiển thị thanh thông báo tải nhanh.
> - **Tối ưu tốc độ mở app:** Tách nhỏ bundle React theo từng trang (`React.lazy` + `Suspense`).
>
> **Tính năng từ v0.4.3:**
> - **Lịch trực quan Tuần / Tháng** (tab **Lên lịch đăng → Lịch trực quan**): kéo-thả bài sang ngày khác để dời lịch tức thì.
> - **Tự đăng bình luận đầu tiên (First Comment)** trên cả đăng cục bộ và Lịch Đám mây 24/7.
> - **Ảnh bìa Reels (`cover_url` / `thumb_offset`)** ngay khi tạo bài video.
> - **Thống kê hiệu suất (`Instagram Insights`)** ngay trên màn hình **Tổng quan** (tự fallback về Likes/Comments nếu thiếu quyền insights).
> - **Sửa Preview bài đăng:** Hiển thị đúng `@username` thật thay vì `instagram_account`.
>
> **Tính năng từ v0.4.2:**
> - **Từ điển thuật ngữ bán hàng (Glossary):** Cài đặt sẵn `freeship → gratis ongkir`, `chốt đơn → checkout sekarang`, `ib shop → DM admin` (chỉnh sửa/thêm mới trong **Cài đặt → Dịch thuật**).
> - **1 bài Việt → Tự tạo thêm bản dịch song song** ngay trong **Tạo bài đăng**, **Thêm nhiều bài hàng loạt**, và **Nhập Excel / CSV**.
> - **Mở rộng ngôn ngữ đích (`VI → ID / EN / TH / MS`)**, cờ Thái Lan & Malaysia (dùng chuẩn mã ISO **`ms`**), và **Kho Hashtag thị trường Indonesia** (`VN` / `ID` / `GLOBAL`).
> - **Dịch từng nhánh Spintax `{A|B}`** trên **mọi engine** kể cả `MyMemory`, `Google Cloud`, `LibreTranslate`.
>
> **Tính năng từ v0.4.1:**
> - **Công tắc “Tự đẩy lên Cloud luôn khi bấm Áp dụng lịch”** ngay trong **Lên lịch hàng loạt** (gộp 2 thao tác thành 1).
> - **Video Reels nặng tối đa 300 MB trên Cloud** nhờ upload nhiều phần R2 Multipart (`10 MiB`/phần).
> - **Dời lịch & Thử lại trực tiếp trên bảng Lịch Đám mây** (kèm tự làm mới token nếu có).
>
> **Tính năng từ v0.4.0:**
> - **Lịch Đám mây 24/7 — Tắt máy vẫn tự đăng đúng giờ:**
>   - Dán khóa **`SCHEDULER_API_KEY`** (do quản trị viên cung cấp riêng) vào **Cài đặt → Lịch Đám mây 24/7 → Lưu khóa Đám mây**.
>   - Sau khi đặt lịch trong **Lên lịch đăng**, bấm **Đẩy lên Đám mây (Tắt máy vẫn đăng)**. Ảnh/video được tải lên bucket R2 riêng (**không** bị tự xóa sau 1 ngày) và token Instagram được mã hóa **AES-256-GCM** trong D1; Cloudflare Worker Cron chạy mỗi phút để tự đăng kể cả khi bạn đã thoát ứng dụng hoặc tắt hẳn máy tính.
>   - Khi đăng xong (hoặc hủy lịch), token và media trên Cloud được xóa ngay lập tức.
>
> **Tính năng từ v0.3.8:**
> - **Nâng cấp mạnh dịch bài đăng Instagram dài (`VI → ID`):**
>   - **Đóng gói nhiều dòng thông minh:** Ghép các dòng liên tiếp vào chung gói dịch (giảm 4–5× số lần gọi mạng, giữ nguyên dòng trống, bỏ qua dòng chỉ chứa `#hashtag`/URL/emoji và giữ ngữ cảnh liền mạch).
>   - **Bộ nhớ đệm & Retry tự động:** Tái sử dụng ngay các đoạn đã dịch khi bạn chỉ sửa 1 dòng trên bài dài; tự thử lại nếu nghẽn mạng tạm thời.
>   - **Thanh tiến trình trực tiếp & Cảnh báo giới hạn 2.200 ký tự:** Theo dõi `%` theo thời gian thực khi dịch bài dài/hàng loạt và cảnh báo ngay khi bản dịch Bahasa Indonesia vượt giới hạn Instagram.
>   - **Chọn nhanh AI 1 bấm:** Trong **Cài đặt → Dịch thuật Việt → Indonesia → OpenAI / AI tương thích**, có sẵn nút điền nhanh **OpenAI**, **Google Gemini**, **Groq** và **Ollama (Local — không cần API Key)**.
>
> **Tính năng từ v0.3.7:**
> - **Dịch văn bản từ Tiếng Việt sang Tiếng Indonesia (`VI → ID`):**
>   - Thêm trang **Dịch Việt → Indo** ở thanh điều hướng bên trái (dịch văn bản đơn với phím tắt `Ctrl+Enter` và dịch hàng loạt tối đa 50 đoạn ngăn cách bằng `---` hoặc dòng trống).
>   - Tự động giữ nguyên **`#hashtag`**, **`@mention`**, đường dẫn URL và biến `{index}`; lưu 15 bản dịch gần nhất và có nút **Tạo bài mới** chuyển thẳng bản dịch sang màn hình đăng bài.
>   - Tích hợp nút **Dịch VI → ID** (kèm hoàn tác về bản gốc) ngay trong hộp thoại **Tạo bài đăng mới**, **Thêm nhiều bài cùng lúc** và **Chỉnh sửa bài**.
>   - Mặc định dùng **MyMemory miễn phí** (không cần API Key); có thể vào **Cài đặt → Dịch thuật Việt → Indonesia** để nhập email (tăng hạn mức 5.000 → 50.000 ký tự/ngày) hoặc dùng **Google Cloud Translation v2 / LibreTranslate / OpenAI-compatible AI**.
>
> **Tính năng từ v0.3.6:**
> - **Hỗ trợ song song 2 Phương án kết nối (`FB / BM` và `IG Độc lập`):**
>   - **Phương án 1:** Giữ nguyên toàn bộ luồng cũ cho tài khoản Instagram đã kết nối **Facebook Page / Business Manager**.
>   - **Phương án 2 (Mới):** Cho phép kết nối & tự động đăng bài lên tài khoản Instagram **Creator / Business Độc lập** mà **KHÔNG cần Facebook Page hay Business Manager** — bằng nút **Đăng nhập 1 bấm bằng Instagram** hoặc dán thẳng **Instagram Access Token (`IGAA...`)** ngay trong Cài đặt.
>   - Hiển thị huy hiệu phân biệt rõ (`FB / BM` vs `IG Độc lập`) trên từng tài khoản và đồng bộ đầy đủ qua 4 ngôn ngữ (**Tiếng Việt**, **English**, **Русский**, **简体中文**).
> - **Nâng cấp Relay Worker & Dự phòng Video thông minh:** Hỗ trợ đồng thời OAuth Facebook và OAuth Instagram (`graph.instagram.com`); tự động dự phòng qua adapter đám mây nếu upload Reels trực tiếp không khả dụng.

---

## Phần 1: Chuẩn bị tài khoản Instagram trước khi dùng (Chọn 1 trong 2 Phương án)

> **Lưu ý bắt buộc từ Meta API:** Dù dùng Phương án 1 hay Phương án 2, tài khoản Instagram **không được để ở chế độ Cá nhân (Personal)**. Hãy mở app Instagram trên điện thoại → **Cài đặt → Loại tài khoản và công cụ → Chuyển sang Tài khoản Chuyên nghiệp** (*Creator / Người sáng tạo* hoặc *Business / Doanh nghiệp*). Thao tác chỉ mất ~10 giây, miễn phí và **không bắt buộc liên kết Facebook Page**.

### Phương án 1: IG đã kết nối Facebook Page / Business Manager (`FB / BM`)
- Phù hợp cho doanh nghiệp, agency hoặc người quản lý nhiều kênh Instagram gắn cùng các Trang Facebook / BM.
- Cần: Tài khoản IG **Chuyên nghiệp** đã liên kết với 1 **Trang Facebook (Facebook Page)**.

### Phương án 2: IG Độc lập chưa kết nối Facebook / BM (`IG Độc lập`)
- Phù hợp cho tài khoản cá nhân muốn giữ riêng rẽ, **không muốn liên kết với Facebook Page hay Meta Business Manager**.
- Chỉ cần: Chuyển nick Instagram sang **Creator hoặc Business** ngay trên app điện thoại (không cần tạo Facebook Page hay BM).

---

## Phần 2: Đăng nhập & Kết nối nhiều tài khoản Instagram

### Cách 1: Dùng Phương án 1 — Đăng nhập Facebook / BM (1 bấm)
1. Mở phần mềm **Instagram Bulk Publisher** → ngay tại **Tổng quan** hoặc **Cài đặt → Phương án 1**, bấm **Đăng nhập 1 bấm qua Facebook / BM**.
2. Trình duyệt mở ra → đăng nhập tài khoản Facebook của bạn và tích chọn các Trang / Tài khoản Instagram muốn cấp quyền → phần mềm tự nhận tất cả kênh IG liên kết (`@username • FB / BM • Đã kết nối`).
3. **Muốn thêm từ nick Facebook khác:** Chuyển nick Facebook trên trình duyệt trước, rồi bấm **+ Thêm tài khoản qua Facebook / BM**.

### Cách 2: Dùng Phương án 2 — IG Độc lập (Không cần Facebook Page hay BM)
Bạn có thể chọn **1 trong 2 cách** ngay trong khung **Phương án 2** của phần **Cài đặt**:
1. **Cách A — Đăng nhập 1 bấm bằng Instagram (Nếu Relay Worker đã bật `IG_APP_ID`):**
   - Bấm **Đăng nhập 1 bấm bằng Instagram** (tại Tổng quan hoặc Cài đặt) → đăng nhập bằng đúng **username/mật khẩu Instagram** → bấm cho phép.
2. **Cách B — Dán Instagram Access Token `IGAA...` (Dùng được ngay lập tức, không cần Relay OAuth IG):**
   - Trong [Meta for Developers](https://developers.facebook.com/) → mở Meta App của bạn → sản phẩm **Instagram → API setup with Instagram login**.
   - Thêm tài khoản Instagram (Creator/Business) của bạn làm *Instagram Tester* (hoặc App đã Live) → bấm **Generate token** để nhận chuỗi bắt đầu bằng `IGAA...`.
   - Mở **Cài đặt → Phương án 2 → Kết nối ngay bằng Instagram Access Token** → dán chuỗi `IGAA...` *(có thể nhập thêm **Instagram App Secret** để phần mềm tự đổi sang token dài hạn 60 ngày và bấm **Gia hạn 60 ngày** tự động)* → nhấn **Kết nối IG Độc lập**.

> **Lưu ý:** Toàn bộ ảnh gốc, video gốc và database chiến dịch nằm 100% trên máy Windows của bạn. Token truy cập của cả 2 phương án đều được mã hóa tách biệt trong **Windows Credential Manager**. Ảnh tạm chuyển tiếp qua Relay Worker sẽ tự động bị xóa ngay sau khi đăng xong.

---

## Phần 3: Tùy chỉnh Relay Server / Self-Host (Chỉ dành cho Admin / Kỹ thuật)

Phần mềm đã tích hợp sẵn Relay Server mặc định. Nếu là admin muốn đổi sang một Cloudflare Worker khác do bạn tự host từ thư mục `hạ tầng Cloud`:
1. Mở **Cài đặt** → bấm mở rộng mục **Cài đặt nâng cao (Dành cho Kỹ thuật / Tự vận hành)**.
2. Trong mục **2. Tùy chỉnh máy chủ trung chuyển / S3 / Cloudflare R2 / HTTPS riêng**, sửa **Địa chỉ máy chủ trung chuyển (HTTPS)** thành URL Worker mới của bạn (hoặc dán khóa API nếu có) rồi bấm **Lưu cài đặt nâng cao**.

*(Hướng dẫn chi tiết triển khai mới từ `hạ tầng Cloud` nằm trong [hạ tầng CloudREADME.md](hạ tầng CloudREADME.md)).*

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

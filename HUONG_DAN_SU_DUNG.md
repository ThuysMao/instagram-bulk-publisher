# HƯỚNG DẪN SỬ DỤNG — INSTAGRAM BULK PUBLISHER (v1.8.0)

**Phát triển bởi:** ThuysMao ([thuysmao.com](https://thuysmao.com)) • Copyright © 2026 ThuysMao. All rights reserved.

**Instagram Bulk Publisher** giúp bạn quản lý, kiểm tra thông số media, dịch nội dung đa thị trường (`VI → ID / EN / TH / MS`), lên lịch trực quan (trên máy & **Cloud 24/7 tắt máy vẫn đăng**) và đăng hàng loạt (**tối đa 100 bài/chiến dịch**) lên **nhiều tài khoản Instagram Professional cùng lúc** qua **API chính thức của Meta**.

---

## Cập nhật nổi bật gần đây
- **v1.8.0 — Đánh dấu tag `Đã đăng` trên ảnh/video trong Thư viện Media:**
  - Mọi ảnh/video đang gắn với bài viết ở trạng thái `Đã đăng` (`PUBLISHED`, chưa xóa) sẽ tự hiển thị nhãn màu xanh ngọc **`Đã đăng`** (hoặc **`Đã đăng ×N`** nếu đã đăng nhiều bài) ở **góc trên bên phải** của thẻ, xếp gọn ngay phía trên nhãn kiểm tra thông số.
  - Bổ sung bộ đếm **`Đã đăng: X`** trên thanh thống kê và tùy chọn lọc **`Đã đăng`** trong danh sách trạng thái để nhanh chóng tránh đăng lặp lại tệp cũ.
- **v1.7.1 — Sửa triệt để lỗi lịch đăng & chống đăng trùng Local / Cloud 24/7:**
  - Khi bài được đẩy lên **Cloud 24/7**, scheduler trên máy và cảnh báo bài quá hạn sẽ **tự động bỏ qua bài đó** để tránh đăng trùng 2 lần nếu máy tính vẫn mở lúc đến giờ hẹn (khi hủy lịch trên Cloud hoặc xóa lịch thì tự trả lại quyền quản lý cục bộ).
  - So sánh giờ đăng bằng **`DateTime<Utc>`** chính xác (loại bỏ lỗi so sánh chuỗi `Z` vs `+00:00` / `+07:00`) và chuẩn hóa mốc UTC khi lưu.
  - Ngăn đặt lại lịch đè lên bài đã `PUBLISHED`, mở rộng hỗ trợ múi giờ (`UTC`, Moscow `+3`, VN/TH/ID `+7`, SG/MY/CN `+8`, JP/KR `+9`).
- **v1.7.0 — Xóa bài đăng ngay trên ứng dụng (xóa luôn cả trên Instagram):**
  - Với các bài `Đã đăng` có `IG Media ID`, bấm nút thùng rác trong **Quản lý bài đăng** hoặc **Trung tâm đăng bài** để chọn: **Xóa cả trên Instagram & app**, **Chỉ xóa trong app**, hoặc **Mở trên Instagram**.
  - Lưu ý từ Meta API: xóa trên Instagram là vĩnh viễn, chỉ hỗ trợ tài khoản **`FB / BM`** có quyền **`instagram_manage_contents`** (token cũ cần đăng nhập lại sau khi bật quyền trong Meta App), không hỗ trợ `IG Độc lập` và bài đang chạy quảng cáo. Nếu Meta từ chối xóa, ứng dụng vẫn giữ nguyên bản ghi và báo rõ lỗi kèm nút **Mở trên Instagram**.
- **v1.6.4 — Sắp xếp lại thứ tự menu bên trái:** đưa **Dịch Việt → Indo** và **Thư viện ảnh & video** xuống dưới **Lên lịch đăng** và **Trung tâm đăng bài** (đồng bộ luôn thứ tự trong `Ctrl+K`).
- **v1.6.3 — Nút "Đăng ngay" trên từng bài viết:**
  - Bổ sung nút **Đăng ngay** trực tiếp trên mỗi bài chưa đăng tại **Quản lý bài đăng**, **Trung tâm đăng bài** và **Lên lịch đăng → Lên lịch từng bài** để đăng lập tức (bỏ qua thời gian chờ Safe Mode giữa bài) và tự động cập nhật trạng thái theo thời gian thực.
- **v1.6.2 — Sửa lỗi phản hồi Cloud Relay khi tải ảnh/video đăng bài:**
  - Cập nhật khớp hoàn toàn JSON trả về `public_url` / `remote_key` từ máy chủ Cloud Relay & Cloud R2 (vẫn hỗ trợ alias `url` / `key` cho máy chủ tự triển khai) và gửi đúng `remote_key` / `public_url` / `kind` khi đẩy lịch lên Cloud 24/7.
- **v1.6.1 — Sửa lỗi kẹt hàng đợi `Đang chờ đăng` & ghi log từng bước thời gian thực:**
  - Khôi phục tên dịch vụ **Windows Credential Manager (`InstagramBulkPublisher`)** tương thích trực tiếp với token đăng nhập và mã đồng bộ Cloud 24/7 từ bản `v1.5.0` gốc (kèm fallback đọc dữ liệu lưu ở `com.thuysmao.instagrambulkpublisher`).
  - **Kiểm tra thử (Dry Run)** giờ tự kiểm tra xem Access Token có thực sự tồn tại trong Credential Manager hay không.
  - Sửa triệt để lỗi nuốt lỗi khiến bài kẹt ở `Đang chờ đăng`: mọi bước `UPLOADING` / `PROCESSING` / `PUBLISHING` và lỗi đều hiện ngay trong **Nhật ký thực thi** và cập nhật chuẩn trạng thái hàng đợi.
- **v1.6.0 — Căn chuẩn giữ nguyên tên gốc & tự xóa thay thế tệp gốc:**
  - Khi căn chuẩn bằng **Kiểm tra tệp lỗi** (tự động tuần tự) hoặc nút **Tự căn chuẩn IG** (thủ công), ứng dụng luôn xuất ra tệp tạm trước, xác minh hợp lệ rồi **đổi về đúng tên gốc và xóa tệp gốc** để thay thế (với `.png → .jpg` hoặc `.mov → .mp4` vẫn giữ nguyên tên tệp không thêm `_igfit`; nếu gặp lỗi hoặc tệp đang bị khóa sẽ tự khôi phục nguyên trạng tệp gốc).
  - Tự xóa thumbnail cũ không còn dùng và cập nhật trực tiếp bản ghi trong thư viện SQLite (không tạo thẻ trùng).
- **v1.5.2 — Kiểm tra tệp lỗi & tự động căn chuẩn IG tuần tự (chống nghẽn/crash):**
  - Khi bấm **Kiểm tra tệp lỗi**, ứng dụng xử lý **lần lượt từng tệp một** (ưu tiên ảnh trước, video sau, có nghỉ ngắn giữa các tệp) kèm **thanh tiến trình, tên tệp đang xử lý, bộ đếm (`Đã căn chuẩn / Hợp lệ / Thiếu tệp / Bỏ qua-Lỗi`) và nút Dừng**.
  - Các ảnh/video bị `Cảnh báo` hoặc `Không đạt` có thể sửa được sẽ tự động căn chuẩn IG (ảnh nền trắng JPEG < 8 MB / rộng ≥ 320px; video nền mờ `9:16` qua FFmpeg `-threads 2`, chạy ẩn không nháy cửa sổ console), **giữ nguyên tên gốc, xóa bản gốc để thay thế an toàn** (từ `v1.6.0`) và cập nhật thẳng bản ghi trong thư viện (không tạo thẻ trùng).
  - Các tác vụ nặng chạy trên luồng nền `spawn_blocking` nên giao diện không bị đơ; lỗi trên 1 tệp sẽ được ghi nhận và bỏ qua để không làm dừng hoặc crash cả đợt.
- **v1.5.1 — Chọn tất cả / Xóa hàng loạt Media & Sửa cài FFmpeg 1 bấm:**
  - **Thư viện ảnh & video:** Bổ sung ô checkbox trên từng thẻ, nút **Chọn tất cả / Bỏ chọn hết** theo đúng bộ lọc hiện tại (tìm kiếm / loại tệp / trạng thái), hiển thị số lượng đã chọn và hộp thoại xác nhận **Xóa đã chọn** (chỉ gỡ bản ghi khỏi thư viện SQLite, **giữ nguyên tệp gốc trên máy tính** và bỏ qua an toàn các tệp đang được bài đăng sử dụng).
  - **Cài tự động FFmpeg 1 bấm ổn định hơn:** Tự tìm file nhị phân đệ quy, tự cứu tệp từ thư mục tạm WinGet khi manifest `Gyan.FFmpeg.Essentials` 9.1 lỗi đường dẫn, fallback sang `Gyan.FFmpeg`, fallback tải trực tiếp bản zip từ `gyan.dev`, ẩn cửa sổ console và hiển thị chi tiết lỗi trực tiếp trên banner.
  - **Sửa lỗi khôi phục sao lưu SQLite:** Giải phóng tham chiếu mượn trước khi chạy migration sau khi restore backup.
  - **Sửa lỗi khởi động ứng dụng:** Chuyển `tokio::spawn` sang `tauri::async_runtime::spawn` trong scheduler nền và batch worker để không bị văng app ngay khi mở (`there is no reactor running`).
- **v1.5.0 — Hoàn thiện cho máy mới (Cloud Recurring, FFmpeg 1 bấm & chống lỗi đăng nhập):**
  - **Lên lịch lặp lại (`DAILY` / `WEEKLY`) trên Cloud 24/7:** Tắt máy tính vẫn tự sinh lượt kế tiếp sau khi đăng xong (bấm Hủy bài trên Cloud để dừng lặp & xóa file).
  - **Nút Cài tự động FFmpeg (1 bấm)** trong **Thư viện Media** cho máy Windows chưa có FFmpeg (ảnh JPG/PNG dùng được ngay).
  - Tự nhận biết trạng thái máy chủ cho nút Đăng nhập IG Độc lập 1 bấm và hướng dẫn dán token `IGAA...` rõ ràng nếu chưa bật.
- **v1.4.0 — Cloud 24/7 Tự động cho MỌI người dùng (Multi-tenant, không cần nhập Key):** Bất kỳ ai tải ứng dụng từ GitHub về đều dùng được ngay tính năng **tắt máy vẫn tự đăng**. Ứng dụng tự tạo mã thiết bị 256-bit riêng (lưu trong Windows Credential Manager), cách ly hoàn toàn danh sách bài, file R2 và token AES-256-GCM giữa từng người dùng. Trong **Cài đặt → `Cloud 24/7 & Media`** có thêm nút **Sao chép mã đồng bộ** (nếu muốn quản lý cùng 1 lịch trên 2 máy tính) và **Tạo mã mới**.
- **v1.3.2 / v1.3.1 — Màn hình Intro Animation *Liquid Glass Orb*:** Khi mở app sẽ hiện hoạt ảnh quả cầu thủy tinh chất lỏng đa sắc (~1.8s, bấm chuột hoặc nhấn `ESC` để bỏ qua ngay); có công tắc **Bật/Tắt** và nút **Xem lại** ngay trong **Cài đặt → Giao diện & Hệ thống**.
- **v1.3.0 — Giao diện 5 Tab, Kéo-thả Lưới 3×3, Click gắn @tag, Chuông thông báo, Phím tắt & Thùng rác 7 ngày:**
  - **Cài đặt chia 5 tab gọn gàng:** *Tài khoản & Nhóm* | *Mẫu & Hashtag* | *Dịch thuật & Từ điển* | *Cloud 24/7 & Media* | *Giao diện & Hệ thống*.
  - **Bấm trực tiếp lên ảnh Feed trong khung Xem trước** để ghim `@user_tag` tại đúng vị trí sản phẩm (tự mở mục tọa độ để gõ `@username`).
  - **Kéo-thả 2 ô trên Lưới IG 3×3** để hoán đổi lịch đăng và phối màu trang cá nhân nhanh chóng.
  - **Chuông Thông báo (`🔔`)** trên thanh tiêu đề lưu lịch sử 50 sự kiện gần nhất.
  - **Biểu đồ Insights (`Views / Reach / Saved`)** trên Tổng quan + phím tắt **`Ctrl+K`** (chuyển trang/tìm lệnh) & **`Ctrl+N`** (mở Tạo bài mới).
  - **Nạp động 4 gói ngôn ngữ** giúp khởi động app nhanh hơn (`index` bundle < 500 kB).
  - **Cảnh báo Token sắp hết hạn (`< 10 ngày`)** kèm nút **Gia hạn tất cả 1 bấm**.
  - **Thùng rác khôi phục 7 ngày:** Xóa bài sẽ chuyển vào Thùng rác để khôi phục hoặc xóa vĩnh viễn (tự dọn sau 7 ngày).
- **v1.2.0 — Tự động cập nhật 1 bấm ngay trong app:** Khi có bản mới trên GitHub Releases, bấm **Cập nhật ngay** ở banner trên cùng (hoặc **Kiểm tra & Cập nhật** trong **Cài đặt → Giới thiệu**). Ứng dụng tự tải về, hiển thị `%` tiến trình, kiểm tra **header PE (`MZ`) & mã SHA-256**, tự cài đè đúng bản (`portable` hoặc `setup.exe`) và khởi động lại ngay.
- **v1.1.0 — Bộ công cụ chuẩn Meta Business Suite:**
  - **Soạn bài 2 cột Live Preview** (Feed / Reels / Story cập nhật tức thì).
  - **Đăng Tin `STORIES` (24h)** trên cả máy & **Cloud 24/7**.
  - **Vị trí (`location_id`), Tag `@username` (`user_tags`), SEO ảnh (`alt_text`), Tên âm thanh Reels (`audio_name`).**
  - **Đăng song song Instagram + Facebook Page** (`FB / BM`, cần bật `pages_manage_posts`).
  - **Lên lịch lặp lại (`Recurring`):** Hàng ngày hoặc chọn thứ trong tuần (`T2–CN`).
  - **Tối ưu kéo Instagram Insights:** Thử fallback `views,reach,saved`, không ngắt các bài cũ khi 1 bài lỗi `400`, hiện rõ mã lỗi gốc từ Meta.
- **v1.0.1 — Tự căn chuẩn cả ảnh & video giữ nguyên tỉ lệ gốc (không cắt mất):** Đổi toàn bộ khung xem trước trong app sang `object-contain` (Thư viện media, Bảng bài đăng, Lưới 3×3, ảnh bìa Reels); mở hộp thoại **Tự căn chuẩn IG** cho cả **ảnh** lẫn **video** (qua FFmpeg) với 3 kiểu nền (**Nền mờ / Trắng / Đen**) và tùy chọn video (**Giữ nguyên tỉ lệ gốc** hoặc **Khung Reels `9:16` `1080×1920`**).
- **v1.0.0 — Phiên bản chính thức cho người dùng & shop vận hành:**
  - **Người mới dễ dùng ngay:** Checklist khởi động 3 bước trên Tổng quan, nút **`? Hướng dẫn`** ngay trên thanh tiêu đề, gợi ý sửa lỗi Meta tiếng Việt kèm nút hành động 1 bấm (`190`, `2207042`, `9004`, `36003`, `9007`, `10`/`200`...).
  - **Tăng tốc hàng ngày:** **Lưới xem trước IG 3×3**, **Sửa hàng loạt (Bulk Edit)**, **Kho mẫu Caption**, **Kéo-thả ảnh/video trực tiếp**, **Đăng lệch giờ giữa nhiều kênh (`+5`/`+10` phút)**, và **Tự căn chuẩn ảnh (`Auto-fit IG`)** thêm viền trắng & nén JPEG < 8 MB ngay trong app.
- **v0.4.8 — Gỡ bỏ hoàn toàn Nhập Excel / CSV:** Làm gọn giao diện và mã nguồn để người dùng mới dễ thao tác ngay bằng **Tạo bài mới** và **Thêm nhiều bài hàng loạt (1–100)** trực quan hơn (báo cáo xuất CSV/JSON sau khi đăng vẫn giữ nguyên).
- **v0.4.7 — Nâng cấp Ảnh bìa Reels / Thumbnail toàn diện:** Thêm **thanh kéo xem trước frame trực tiếp trên video** (`ReelsCoverPicker`), nút gỡ ảnh bìa/mốc giây, mở rộng sang **Sửa bài viết** và **Tạo hàng loạt**, sửa lỗi không xóa được ảnh bìa cũ khi sửa bài.
- **v0.4.6 — Giao diện co giãn chuẩn (`1024×700` → `1920px+`):** Căn giữa mọi trang khi phóng to toàn màn hình; tự co giãn `Sidebar`, `TopBar`, `Tabs`, hộp thoại, thanh lọc, lưới KPI và **Lịch trực quan** để không bị chèn ép hay tràn khung khi thu nhỏ.
- **v0.4.5 — Bỏ hạn mức `X/100` cục bộ:** Chỉ giữ giới hạn **100 bài/chiến dịch**; gỡ kiểm tra chặn trước & nhãn `Hạn mức: X/100` trên toàn app *(nếu máy chủ Meta trả lỗi `2207042`, app vẫn báo rõ lỗi gốc)*; cố định badge `FB / BM` trên 1 dòng.
- **v0.4.4 — Nhóm tài khoản, Tự báo cập nhật & Tối ưu tốc độ:** Thêm **Nhóm / Thẻ tài khoản** chọn 1 bấm, tự kiểm tra bản mới trên GitHub Releases khi mở app, tách nhỏ bundle React (`React.lazy` + `Suspense`) giúp khởi động nhanh.
- **v0.4.3 — Lịch trực quan, Bình luận đầu, Ảnh bìa Reels & Insights:** Thêm **Lịch Tuần / Tháng kéo-thả**, **First Comment** (cục bộ & Cloud), **ảnh bìa Reels (`cover_url` / `thumb_offset`)**, thống kê **Instagram Insights** trên Tổng quan, và sửa `@username` thật ở hộp thoại Xem trước.
- **v0.4.2 — Dịch đa thị trường & Bán hàng Indonesia:** Thêm **Từ điển bán hàng (Glossary)**, **1 bài Việt → Tự tạo bản dịch song song** (Tạo bài / Hàng loạt / Excel), mở rộng **`VI → ID / EN / TH / MS`** (chuẩn ISO `ms` cho Malay), **Kho Hashtag theo thị trường (`VN`/`ID`/`GLOBAL`)**, và dịch tách nhánh **Spintax `{A|B}`** trên mọi engine.
- **v0.4.1 & v0.4.0 — Lịch Đám mây 24/7 Pro:** Công tắc **Tự đẩy lên Cloud khi bấm Áp dụng lịch**, upload **Reels nặng 40–300 MB** qua R2 Multipart, **Dời lịch & Thử lại** trên Cloud, Cloudflare Worker Cron + D1 mã hóa token **AES-256-GCM** + R2 riêng tự xóa file khi đăng xong.
- **v0.3.8 & v0.3.7 — Dịch bài đăng dài (`VI → ID`):** Đóng gói nhiều dòng thông minh, cache chunk, retry tự động, tiến trình trực tiếp, cảnh báo vượt 2.200 ký tự IG, preset nhanh **OpenAI / Gemini / Groq / Ollama**.
- **v0.3.6 — Song song 2 Phương án kết nối (`FB / BM` & `IG Độc lập`):** Giữ nguyên luồng FB/BM và bổ sung kết nối trực tiếp tài khoản IG Creator/Business không cần Facebook Page hay BM.

---

## Phần 1: Chuẩn bị tài khoản Instagram (Chọn 1 trong 2 Phương án)

> **Lưu ý bắt buộc từ Meta API:** Dù dùng Phương án 1 hay Phương án 2, tài khoản Instagram **không được để ở chế độ Cá nhân (Personal)**. Hãy mở app Instagram trên điện thoại → **Cài đặt → Loại tài khoản và công cụ → Chuyển sang Tài khoản Chuyên nghiệp** (*Creator / Người sáng tạo* hoặc *Business / Doanh nghiệp*). Thao tác chỉ mất ~10 giây, miễn phí và **không bắt buộc liên kết Facebook Page**.

### Phương án 1: IG đã kết nối Facebook Page / Business Manager (`FB / BM`)
- Phù hợp cho doanh nghiệp, agency hoặc người quản lý nhiều kênh Instagram gắn với Trang Facebook / BM.
- Cần: Tài khoản IG **Chuyên nghiệp** đã liên kết với 1 **Trang Facebook (Facebook Page)**.

### Phương án 2: IG Độc lập chưa kết nối Facebook / BM (`IG Độc lập`)
- Phù hợp cho tài khoản muốn giữ riêng rẽ, **không muốn liên kết Facebook Page hay Meta Business Manager**.
- Chỉ cần: Chuyển nick Instagram sang **Creator hoặc Business** ngay trên app điện thoại.

---

## Phần 2: Đăng nhập, Quản lý nhiều tài khoản & Nhóm tài khoản

### Cách 1: Phương án 1 — Đăng nhập Facebook / BM (1 bấm)
1. Mở phần mềm **Instagram Bulk Publisher** → tại **Tổng quan** hoặc **Cài đặt → Phương án 1**, bấm **Đăng nhập 1 bấm qua Facebook / BM**.
2. Trình duyệt mở ra → đăng nhập tài khoản Facebook và tích chọn các Trang / Tài khoản Instagram muốn cấp quyền → phần mềm tự nhận tất cả kênh IG liên kết (`@username • FB / BM • Đã kết nối`).
3. **Thêm từ nick Facebook khác:** Chuyển nick Facebook trên trình duyệt trước, rồi bấm **+ Thêm tài khoản qua Facebook / BM**.

### Cách 2: Phương án 2 — IG Độc lập (Không cần Facebook Page hay BM)
Trong khung **Phương án 2** của phần **Cài đặt**:
1. **Cách A — Đăng nhập 1 bấm bằng Instagram:** Nếu Relay đã bật `IG_APP_ID`, bấm **Đăng nhập 1 bấm bằng Instagram** và đăng nhập trực tiếp bằng tài khoản IG.
2. **Cách B — Dán Instagram Access Token `IGAA...` (Dùng ngay):**
   - Trong [Meta for Developers](https://developers.facebook.com/) → mở Meta App → **Instagram → API setup with Instagram login**.
   - Thêm tài khoản IG làm *Instagram Tester* (hoặc App đã Live) → bấm **Generate token** để nhận mã `IGAA...`.
   - Mở **Cài đặt → Phương án 2** → dán chuỗi `IGAA...` *(tùy chọn nhập thêm **Instagram App Secret** để đổi token 60 ngày và bấm **Gia hạn 60 ngày**)* → nhấn **Kết nối IG Độc lập**.

### Gom Nhóm / Thẻ tài khoản (`Account Groups`)
- Vào **Cài đặt → Nhóm / Thẻ tài khoản (Chọn cả nhóm 1 bấm)**.
- Nhập tên nhóm (VD: `Team VN`, `Team Indo`, `Reels Test`), tích chọn các `@username` thuộc nhóm → bấm **Thêm nhóm**.
- Khi **Tạo bài** hoặc **Tạo hàng loạt**, bấm chip tên nhóm để chọn/bỏ chọn cả nhóm chỉ bằng **1 cú nhấp**.

> **Bảo mật:** Ảnh gốc, video gốc và database chiến dịch nằm 100% trên máy Windows của bạn. Token truy cập được lưu tách biệt trong **Windows Credential Manager**. Ảnh tạm chuyển tiếp qua Relay Worker tự xóa ngay sau khi đăng xong.

---

## Phần 3: Dịch đa thị trường (`VI → ID / EN / TH / MS`) & Thị trường Indonesia

### 1. Chọn công cụ dịch (Engine)
Vào **Cài đặt → Dịch thuật**:
- **MyMemory (mặc định miễn phí):** Không cần API Key; điền thêm email cá nhân để nâng hạn mức từ `5.000` lên `50.000` ký tự/ngày.
- **Google Cloud Translation v2 / LibreTranslate:** Điền API Key hoặc URL endpoint (hỗ trợ `http://localhost` nếu tự chạy).
- **OpenAI / AI tương thích:** Có sẵn nút chọn nhanh 1 bấm cho **OpenAI**, **Google Gemini** (`gemini-2.5-flash`), **Groq** (`llama-3.3-70b-versatile`) và **Ollama (Local — không cần API Key)**.

### 2. Từ điển thuật ngữ bán hàng (Glossary)
- Trong **Cài đặt → Dịch thuật → Từ điển thuật ngữ bán hàng**, đã cài sẵn:
  - `freeship → gratis ongkir` (`ID`)
  - `chốt đơn → checkout sekarang` (`ID`)
  - `ib shop → DM admin` (`ID`)
- Bạn có thể thêm cặp từ mới, giữ nguyên tên thương hiệu, chọn ngôn ngữ áp dụng (`ID`, `EN`, `TH`, `MS`, hoặc `*` cho tất cả) và bật `Aa` (phân biệt chữ hoa/thường).
- Áp dụng chính xác cho cả engine miễn phí lẫn AI.

### 3. Dịch đơn, Dịch hàng loạt & Dịch Spintax `{A|B}`
- Mở trang **Dịch VI → ID** ở thanh điều hướng bên trái → chọn ngôn ngữ đích (**Indonesia `ID`**, **Anh `EN`**, **Thái `TH`**, **Malaysia `MS`** — dùng đúng mã ISO `ms`).
- **Dịch đơn:** Dán caption dài (hỗ trợ `Ctrl+Enter`), tự động giữ nguyên `#hashtag`, `@mention`, URL, xuống dòng và `{index}`; có thanh tiến trình trực tiếp, cảnh báo khi vượt 2.200 ký tự Instagram và lưu 15 bản dịch gần nhất.
- **Dịch hàng loạt:** Dán tối đa **50 đoạn** ngăn cách bởi dòng `---` hoặc dòng trống.
- **Dịch từng nhánh Spintax `{A|B}`:** Hoạt động trên **tất cả các engine** kể cả `MyMemory`, `Google Cloud` và `LibreTranslate` (giữ nguyên dấu ngoặc nhọn và dấu `|`).
- Trong **Tạo bài / Thêm nhiều bài / Chỉnh sửa**, có nút **Dịch → ID/EN/TH/MS** kèm nút **Hoàn tác** về văn bản gốc.

### 4. Kho Hashtag theo thị trường (`VN` / `ID` / `GLOBAL`)
- Vào **Cài đặt → Kho Hashtag mẫu**, chọn nhãn thị trường (`VN`, `ID`, `GLOBAL`). Có sẵn bộ hashtag bán hàng Indonesia mẫu (hoặc bấm **Thêm bộ Hashtag Indonesia mẫu** nếu chưa có).
- Khi tạo/sửa bài, bấm **`+ Tên nhóm`** ngay dưới ô Hashtag để chèn nhanh không trùng thẻ.

---

## Phần 4: Soạn bài, Bình luận đầu, Ảnh bìa Reels & Tạo bản dịch song song

### 1. Tạo bài đơn / Nhiều ảnh / Reels
- Vào **Quản lý bài đăng → Tạo bài đăng mới**.
- Chọn nhanh **Nhóm tài khoản** hoặc tích từng `@username` mục tiêu.
- Chọn **1 ảnh**, **1 video**, hoặc **2–10 ảnh/video** (tự thành Carousel):
  - Ảnh khuyến nghị `JPG` (≤ 8 MB, rộng 320–1440 px, tỷ lệ 4:5 → 1.91:1). Ảnh `.png` tự chuyển sang `.jpg` tạm khi đăng.
  - Video / Reels: `.mp4` / `.mov` (H.264/AAC, 3 giây – 15 phút, ≤ 300 MB).
- **Bình luận đầu tiên tự động (First Comment):** Đưa toàn bộ `#hashtag` hoặc CTA xuống ô *Bình luận đầu tiên* để caption gọn đẹp hơn (tự đăng ngay sau khi xuất bản trên cả máy và Cloud).
- **Ảnh bìa Reels / Thumbnail (khi chọn video):** Dùng khung **Ảnh bìa Reels** hỗ trợ xem trước trực tiếp:
  - Chọn **ảnh bìa JPG/PNG riêng** (`cover_url`, có xem trước & nút gỡ) **hoặc kéo thanh trượt trên video** để chọn đúng frame lấy làm thumbnail (`thumb_offset`). Nếu đặt cả hai, ảnh bìa riêng được ưu tiên.
  - Hỗ trợ đầy đủ trên **Tạo bài lẻ**, **Sửa bài viết** và **Tạo hàng loạt** (áp dụng cho bài video trong đợt).
- **Tạo thêm bản dịch song song:** Tích ô **Tự tạo thêm bản dịch song song cho tài khoản khác**, chọn ngôn ngữ đích (VD: `ID`) và tích kênh `@shop_indo` → phần mềm tự tạo cùng lúc bản gốc tiếng Việt và bản dịch Bahasa Indonesia.
- Hộp thoại **Xem trước** hiển thị đúng `@username` thật, caption, hashtag và bình luận đầu tiên.

### 2. Tạo hàng loạt (1–100 bài) & Spintax
- Vào **Quản lý bài đăng → Thêm nhiều bài cùng lúc**.
- Hỗ trợ đồng thời `{index}` (đánh số thứ tự `1, 2, 3...`) và **Spintax `{A|B|C}`** (lồng nhau được) cùng tùy chọn **Tự tạo thêm bản dịch song song** (dịch từng nhánh Spintax chuẩn trước khi nhân bản).

### 3. Quản lý Thư viện ảnh & video (Chọn tất cả, Xóa hàng loạt & FFmpeg 1 bấm)
- **Chọn tất cả & Xóa hàng loạt:**
  1. Dùng ô tìm kiếm, bộ lọc **Loại tệp** (`Ảnh` / `Video`) hoặc **Trạng thái** (`Hợp lệ` / `Cảnh báo` / `Không đạt` / `Mất tệp` / **`Đã đăng`**) để thu gọn danh sách cần dọn hoặc kiểm tra tệp chưa đăng.
  2. Các tệp đã từng đăng bài thành công tự động hiện tag **`Đã đăng`** (hoặc **`Đã đăng ×N`**) ở **góc trên bên phải** của thẻ (không tính bài đã chuyển vào Thùng rác hoặc đã xóa trên Instagram).
  3. Tích ô **checkbox** ở góc trên bên trái từng thẻ (thẻ đã chọn sẽ sáng viền nổi bật) hoặc bấm **Chọn tất cả / Bỏ chọn hết** ở thanh thống kê để chọn toàn bộ tệp đang hiển thị.
  4. Bấm **Xóa đã chọn (X)** → xác nhận trong hộp thoại. Thao tác này **chỉ gỡ bản ghi khỏi thư viện SQLite của ứng dụng**, không xóa file gốc trên ổ đĩa; các tệp đang được bài đăng sử dụng sẽ được bỏ qua an toàn và báo số lượng bỏ qua rõ ràng.
- **Cài FFmpeg 1 bấm, tự kiểm tra & tự căn chuẩn tuần tự:** Nếu thấy banner cảnh báo chưa có FFmpeg, bấm **Cài tự động FFmpeg (1 bấm)** (nếu vẫn lỗi, thông báo lỗi sẽ hiện trực tiếp ngay trong banner kèm nút **Tải thủ công**). Sau khi cài xong, khởi động lại app và bấm **Kiểm tra tệp lỗi**:
  1. Ứng dụng sẽ duyệt **lần lượt từng ảnh/video một** (ảnh trước, video sau) để tạo thumbnail còn thiếu và kiểm tra thông số Instagram.
  2. Tệp `Cảnh báo` / `Không đạt` có thể sửa được sẽ tự căn chuẩn IG ra tệp tạm, xác minh hợp lệ rồi **giữ nguyên tên gốc, xóa bản gốc để thay thế an toàn** (không thêm `_igfit`, không nhân đôi thẻ trong thư viện; nếu đổi định dạng `.png → .jpg` hoặc `.mov → .mp4` vẫn giữ nguyên tên tệp gốc).
  3. Theo dõi thanh tiến trình, bộ đếm trực tiếp và có thể bấm **Dừng** bất kỳ lúc nào (chỉ dừng an toàn sau khi tệp hiện tại xử lý xong).
  4. Tệp thiếu, ảnh hỏng không giải mã được, video `< 3 giây` hoặc `> 15 phút` sẽ được bỏ qua an toàn mà không làm crash ứng dụng.

---

## Phần 5: Kiểm tra thử → Đăng ngay (Trung tâm đăng bài)

- **Đăng lẻ 1 bài luôn:** ở bất kỳ màn hình nào trong **Quản lý bài đăng**, **Trung tâm đăng bài** hoặc **Lên lịch đăng → Lên lịch từng bài**, bấm trực tiếp nút **Đăng ngay** cạnh bài viết cần xuất bản — bài sẽ chạy ngay lập tức (0 giây chờ) và ghi log từng bước vào **Nhật ký thực thi**.
- **Xóa bài đã đăng trên Instagram (`v1.7.0`):** bấm biểu tượng **Thùng rác** cạnh bài `Đã đăng` trong **Quản lý bài đăng** hoặc **Trung tâm đăng bài** → chọn **Xóa cả trên Instagram & app** (yêu cầu tài khoản `FB / BM` có quyền `instagram_manage_contents`; nếu thiếu quyền có thể bấm **Mở trên Instagram** để xóa thủ công hoặc **Chỉ xóa trong app**).

1. **Đăng hàng loạt:** chọn các bài từ **Quản lý bài đăng** (tối đa **100 bài/chiến dịch**) → bấm **Chuyển sang Trung tâm đăng bài**.
2. Bấm **Kiểm tra thử** để mô phỏng lỗi tệp media, độ dài caption (≤ 2.200 ký tự), hashtag (≤ 30), kết nối tài khoản và máy chủ trung chuyển (ứng dụng **không** chặn hay báo cảnh báo hạn mức `X/100` cục bộ).
3. Bật/tắt **Chế độ an toàn (chống spam)**:
   - **BẬT (khuyên dùng):** Tự nghỉ ngẫu nhiên **90–180 giây** giữa mỗi bài.
   - **TẮT:** Tự nhập thời gian chờ tối thiểu / tối đa (từ `0` giây).
4. Bấm **Bắt đầu đăng bài**. Có thể dùng **Tạm dừng / Tiếp tục / Dừng hẳn / Thử lại bài lỗi** bất kỳ lúc nào.
   - *Lưu ý:* Nếu phía máy chủ Meta trả lỗi giới hạn rolling 24h (`2207042`), phần mềm tự báo rõ lỗi gốc từ Meta để bạn chờ và thử lại an toàn.
5. Bấm **Xuất CSV** hoặc **Xuất JSON** để lưu báo cáo kèm liên kết & Instagram Media ID.

---

## Phần 6: Lên lịch tự động (Trên máy & Cloud 24/7) + Lịch trực quan

### 1. Lên lịch trên máy (Local)
- **Tab Lên lịch hàng loạt:** Chọn 1–100 bài, ngày giờ bắt đầu, khoảng cách (phút), giờ nghỉ ban đêm (VD: `22:00 → 07:00`), ngày nghỉ trong tuần → bấm **Tính thử lịch đăng** → **Áp dụng lịch hàng loạt**.
- **Tab Lên lịch từng bài:** Đặt hoặc xóa giờ đăng riêng cho từng bài, có nút mũi tên đẩy lẻ từng bài lên Cloud.
- **Tab Lịch trực quan (Tuần / Tháng):** Nhìn toàn cảnh lịch đăng của từng `@username`, **kéo-thả thẻ bài sang ô ngày khác** để dời lịch tức thì (giữ nguyên giờ đăng cũ).
- Bật **Thu nhỏ xuống khay hệ thống** (và **Khởi động cùng Windows** nếu cần) trong **Cài đặt** để phần mềm chạy nền khi đóng cửa sổ. Nếu máy tắt qua giờ hẹn, khi mở lại app sẽ hiện hộp thoại xử lý bài quá hạn (**Đăng ngay / Dời lịch / Bỏ qua**).

### 2. Lịch Đám mây 24/7 (Tắt máy tính vẫn tự đăng — Tự kích hoạt sẵn)
1. **Không cần cài đặt hay nhập khóa!** Ngay khi mở app, phần mềm tự tạo một **mã thiết bị 256-bit riêng** lưu trong Windows Credential Manager và kích hoạt sẵn Cloud 24/7 tách biệt hoàn toàn với người dùng khác.
2. Trong **Lên lịch đăng → Lên lịch hàng loạt**, công tắc **Tự đẩy lên Cloud luôn khi bấm Áp dụng lịch** đã bật sẵn — chỉ cần chọn bài, đặt giờ và bấm **Áp dụng lịch hàng loạt**. *(Muốn quản lý chung 1 lịch trên máy tính thứ 2: vào **Cài đặt → `Cloud 24/7 & Media` → Sao chép mã đồng bộ** rồi dán sang máy kia.)*
3. Hỗ trợ **Ảnh, Carousel và Reels nặng tối đa 300 MB** (tự động chia gói `10 MiB` qua R2 Multipart Upload). Token Instagram được mã hóa **AES-256-GCM** trong D1; Cloudflare Worker Cron chạy mỗi phút để đăng bài và đăng kèm **First Comment** / **ảnh bìa Reels**.
4. Ngay sau khi bài xuất bản thành công (hoặc bị hủy), **token và toàn bộ file media/ảnh bìa trên R2 sẽ tự động bị xóa**.
5. Vào tab **Lịch Đám mây** để xem trạng thái, **Dời lịch** (`Lưu giờ`), **Thử lại** (tự kèm token mới nếu có trong Windows Credential Manager), hoặc **Hủy lịch**; khi mở lại phần mềm, trạng thái `PUBLISHED`/`FAILED` tự đồng bộ về SQLite trên máy.

---

## Phần 7: Thống kê hiệu suất (Instagram Insights) & Cập nhật tự động

- **Instagram Insights (Tổng quan):** Chọn tài khoản `@username` → bấm **Tải thống kê mới nhất** để kéo **Lượt xem (`views`)**, **Tiếp cận (`reach`)**, **Lượt thích (`likes`)**, **Bình luận (`comments`)**, **Lưu bài (`saved`)**, và **Chia sẻ (`shares`)** của 12 bài gần nhất từ Meta Graph API v21+.
  - *Lưu ý:* Nếu tài khoản/Meta App chưa cấp quyền `instagram_manage_insights`, app tự hiển thị thông báo rõ và vẫn thống kê **Lượt thích** & **Bình luận** bình thường.
- **Tự báo phiên bản mới:** Khi mở app, phần mềm tự kiểm tra bản phát hành mới nhất trên GitHub Releases; nếu có bản mới hơn sẽ hiện thanh thông báo nhỏ góc trên kèm nút **Mở trang tải về**.

---

## Phần 8: Cài đặt nâng cao (Kỹ thuật / BM Token / Self-Host)

Mở **Cài đặt → Cài đặt nâng cao (Dành cho Kỹ thuật / Tự vận hành)** nếu bạn muốn:
- **Dùng System User Access Token (Business Manager):** Cấp quyền `instagram_basic`, `instagram_content_publish`, `pages_show_list`, `pages_read_engagement` (tùy chọn `instagram_manage_insights` nếu muốn kéo full Insights) → dán kèm Meta App ID để kết nối không hết hạn.
- **Đổi Relay Server / dùng R2 / S3 / HTTPS riêng:** Sửa **Địa chỉ máy chủ trung chuyển (HTTPS)** hoặc chuyển chế độ sang **Chỉ đăng Video/Reels trực tiếp**, **Cloudflare R2 / S3 riêng**, hoặc **HTTPS PUT / WebDAV** (liên hệ quản trị viên nếu cần tự triển khai máy chủ riêng).

---

## Phần 9: Sao lưu & Phục hồi dữ liệu

- Vào **Cài đặt → Sao lưu & Phục hồi dữ liệu** → bấm **Sao lưu dữ liệu** để xuất tệp `.sqlite` dự phòng (chứa bài đăng, chiến dịch, kho hashtag, từ điển Glossary, nhóm tài khoản, lịch đăng và nhật ký).
- Bấm **Phục hồi từ tệp** để khôi phục dữ liệu (hệ thống tự kiểm tra `PRAGMA integrity_check` trước khi ghi đè). Token bảo mật nằm trong Windows Credential Manager nên không bị xuất ra file backup; khi sang máy mới chỉ cần đăng nhập lại 1 lần.

---

## Phần 10: Giao diện & Ngôn ngữ

- Chọn ngôn ngữ ngay trong **Cài đặt → Giao diện & Tùy chọn vận hành**: **Tiếng Việt**, **English**, **Русский**, **简体中文** (kèm cờ quốc gia).
- Chọn giao diện **Sáng (Mặc định)** hoặc **Tối**.
- Giao diện tự tối ưu từ cửa sổ thu nhỏ **`1024×700`** đến màn hình rộng **`1920px+`** (thanh bên, thanh tiêu đề, các tab, hộp thoại và bảng lịch đều co giãn gọn gàng).

---

**Copyright © 2026 ThuysMao** • Website: [thuysmao.com](https://thuysmao.com)

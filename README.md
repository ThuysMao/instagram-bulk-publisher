# Instagram Bulk Publisher (Windows Desktop v1.8.0)

Phát triển bởi **ThuysMao** • Website: [thuysmao.com](https://thuysmao.com) • Copyright © 2026 ThuysMao.

Phần mềm Windows Desktop giúp quản lý, kiểm tra thông số, dịch đa thị trường, lên lịch (cả trên máy lẫn **Cloud 24/7 tắt máy vẫn đăng**) và tự động đăng bài hàng loạt (**tối đa 100 bài/chiến dịch**) lên **nhiều tài khoản Instagram Professional cùng lúc** qua **API chính thức của Meta**.

---

## Tính năng chính
- **Đánh dấu ảnh/video đã đăng bài trong Thư viện Media (`v1.8.0`):**
  - Tự động hiển thị nhãn **`Đã đăng`** (màu xanh ngọc, hoặc **`Đã đăng ×N`** nếu đã đăng ở nhiều bài) ngay **góc trên bên phải** của mỗi thẻ ảnh/video đã từng xuất bản (xếp gọn phía trên nhãn trạng thái kiểm tra `Hợp lệ` / `Cảnh báo`).
  - Thêm mục lọc **`Đã đăng`** trong bộ lọc trạng thái và bộ đếm **`Đã đăng: X`** trên thanh thống kê thư viện (tính theo các bài `PUBLISHED` đang hoạt động, không cần migrate database).
- **Tối ưu độ chính xác & chống đăng trùng khi lên lịch (`v1.7.1`):**
  - Tự theo dõi các bài đã đẩy sang **Cloud 24/7** (`cloud_managed_post_ids`) để **scheduler trên máy và hộp thoại quá hạn tự bỏ qua**, chống đăng trùng 2 lần khi bạn vẫn mở máy tính lúc đến giờ hẹn (tự đồng bộ khi hủy/xóa lịch/sync Cloud).
  - Chuẩn hóa và so sánh `scheduled_at` bằng `DateTime<Utc>` trong Rust (xóa bỏ lỗi lệch thứ tự chuỗi ASCII giữa `Z`, `+00:00` và `+07:00`).
  - Chặn đặt lại lịch đè lên bài đã `PUBLISHED` và mở rộng nhận diện múi giờ (`UTC`, `UTC+3`, `UTC+7`, `UTC+8`, `UTC+9`).
- **Xóa bài đã đăng cả trong ứng dụng lẫn trên Instagram (`v1.7.0`):**
  - Bấm biểu tượng thùng rác trên bài `Đã đăng` ở **Quản lý bài đăng** hoặc **Trung tâm đăng bài** để mở hộp thoại chọn **Xóa cả trên Instagram & app** (`DELETE /{ig-media-id}`), **Chỉ xóa trong app** (Thùng rác), hoặc **Mở trên Instagram**.
  - **Yêu cầu từ Meta API:** chỉ hỗ trợ tài khoản **`FB / BM` (`FACEBOOK_LOGIN`)** đã cấp quyền **`instagram_manage_contents`** (tài khoản `IG Độc lập` và bài đang chạy quảng cáo chưa xóa được qua API). Nếu token cũ chưa có quyền, app giữ nguyên bài trong ứng dụng, báo rõ hướng dẫn cấp lại quyền & kèm nút mở bài trên Instagram để xóa tay.
- **Sắp xếp lại thanh điều hướng (`v1.6.4`):** chuyển **Dịch Việt → Indo** và **Thư viện ảnh & video** xuống dưới **Lên lịch đăng** và **Trung tâm đăng bài** (đồng bộ cả menu tìm nhanh `Ctrl+K`).
- **Nút "Đăng ngay" trên từng bài viết (`v1.6.3`):**
  - Thêm nút **Đăng ngay** trực tiếp trên mỗi dòng bài chưa đăng ở **Quản lý bài đăng**, **Trung tâm đăng bài** và **Lên lịch đăng → Lên lịch từng bài** để xuất bản tức thì (không chờ nghỉ Safe Mode) kèm cập nhật trạng thái trực tiếp theo thời gian thực.
- **Sửa lỗi phản hồi Cloud Relay khi tải media đăng bài (`v1.6.2`):**
  - Khớp đúng cấu trúc JSON `public_url` / `remote_key` của máy chủ Cloud Relay & Cloud R2 Scheduler thực tế (kèm alias `url` / `key` tương thích worker tự host) và gửi đúng định dạng `remote_key` / `public_url` / `kind` khi tạo lịch Cloud 24/7.
- **Sửa lỗi kẹt hàng đợi `Đang chờ đăng` & nhật ký theo thời gian thực (`v1.6.1`):**
  - Đồng bộ lại tên dịch vụ **Windows Credential Manager (`InstagramBulkPublisher`)** tương thích hoàn toàn với bản `v1.5.0` gốc (kèm fallback đọc dữ liệu cũ từ `com.thuysmao.instagrambulkpublisher`), giữ nguyên token Instagram và khóa Cloud 24/7 không cần đăng nhập lại.
  - Không còn nuốt lỗi khi kiểm tra trước khi tải lên: **Kiểm tra thử (Dry Run)** tự phát hiện thiếu token; các bài lỗi sẽ tự chuyển `Thất bại` kèm thông báo rõ ràng trong **Nhật ký thực thi**.
  - Ghi log thời gian thực từng bước (`UPLOADING` / `PROCESSING` / `PUBLISHING` / `ERROR`) và cập nhật chuẩn trạng thái tác vụ trong hàng đợi.
- **Tự căn chuẩn thay thế trực tiếp tệp gốc (`v1.6.0`):**
  - Cả **Kiểm tra tệp lỗi** (tự động tuần tự) lẫn nút **Tự căn chuẩn IG** (thủ công) giờ đây xuất ra tệp tạm, kiểm tra hợp lệ rồi **đổi về đúng tên tệp gốc và xóa bản gốc để thay thế** (chuyển `.png → .jpg` / `.mov → .mp4` vẫn giữ nguyên tên gốc không thêm `_igfit`; tự khôi phục tệp gốc nếu ghi đè thất bại).
  - Tự dọn thumbnail cũ không còn dùng và cập nhật trực tiếp bản ghi trong thư viện SQLite (không tạo thẻ trùng).
- **Tự động căn chuẩn tuần tự khi Kiểm tra tệp lỗi (`v1.5.2`):**
  - Bấm **Kiểm tra tệp lỗi** trong **Thư viện ảnh & video** sẽ xử lý **từng ảnh/video một theo hàng đợi** (ảnh trước, video sau, có nghỉ ngắn giữa các tệp) kèm **thanh tiến trình trực tiếp, bộ đếm và nút Dừng**, giúp tránh nghẽn CPU/RAM và chống crash ứng dụng.
  - Tự động chạy **Auto-fit IG** cho ảnh lỗi/cảnh báo (nền trắng, nén JPEG < 8 MB, đảm bảo rộng ≥ 320px) và video cần chỉnh tỷ lệ hoặc > 300 MB (nền mờ `9:16` qua FFmpeg `-threads 2`, chạy ẩn không nháy cửa sổ đen); tự bỏ qua tệp thiếu, ảnh hỏng không giải mã được hoặc video quá ngắn (< 3s) / quá dài (> 15p).
  - Cập nhật **tại chỗ** bản ghi trong thư viện SQLite (kể từ `v1.6.0` sẽ giữ nguyên tên gốc và thay thế xóa bản gốc sau khi kiểm tra xong).
  - Chuyển toàn bộ thao tác phân tích & căn chuẩn ảnh/video sang `spawn_blocking` để giao diện luôn mượt không bị đơ.
- **Quản lý Thư viện Media & Sửa cài FFmpeg (`v1.5.1`):**
  - **Chọn tất cả & Xóa hàng loạt trong Thư viện ảnh & video:** Bổ sung checkbox trên từng thẻ media, nút **Chọn tất cả / Bỏ chọn hết** theo đúng bộ lọc hiện tại (tìm kiếm / loại tệp / trạng thái), hiển thị số lượng đã chọn và hộp thoại xác nhận **Xóa đã chọn** (chỉ gỡ bản ghi khỏi thư viện SQLite, **không xóa tệp gốc trên ổ đĩa** và bỏ qua an toàn các tệp đang được bài đăng sử dụng).
  - **Sửa lỗi & tăng độ ổn định cài tự động FFmpeg 1 bấm:** Tự tìm kiếm file nhị phân đệ quy, tự cứu tệp từ thư mục tạm WinGet khi manifest `Gyan.FFmpeg.Essentials` 9.1 lỗi đường dẫn, fallback sang `Gyan.FFmpeg`, fallback tải trực tiếp bản zip từ `gyan.dev`, ẩn cửa sổ console và hiển thị chi tiết lỗi trực tiếp trên banner.
  - **Sửa lỗi khôi phục sao lưu SQLite:** Giải phóng tham chiếu mượn trước khi chạy migration sau khi restore backup.
  - **Sửa lỗi khởi động ứng dụng:** Chuyển `tokio::spawn` sang `tauri::async_runtime::spawn` trong luồng lập lịch nền và tác vụ đăng hàng loạt để tránh crash `there is no reactor running` trên Tauri 2.
- **Hoàn thiện trải nghiệm cho mọi người dùng (`v1.5.0`):**
  - **Lịch lặp lại (`DAILY` / `WEEKLY`) trên Cloud 24/7:** Tắt máy tính vẫn tự động đăng lại Story/bài theo ngày hoặc thứ đã chọn; tự giữ media R2 cho lượt kế tiếp và xóa sạch khi hủy bài; giới hạn công bằng 100 bài tạo/24h mỗi thiết bị.
  - **Cài đặt FFmpeg 1 bấm ngay trong Thư viện Media:** Máy Windows trắng tinh không cần gõ lệnh — bấm nút là tự cài qua WinGet (kèm link tải thủ công dự phòng).
  - **Tự kiểm tra trạng thái Đăng nhập IG Độc lập:** Tự khóa & hướng dẫn rõ ràng nếu máy chủ chưa bật `IG_APP_ID`, tránh báo lỗi khó hiểu.
- **Cloud 24/7 Tự động cho MỌI người dùng tải từ GitHub (`v1.4.0`):** Không cần dán API key hay `.env`! Lần mở app đầu tiên sẽ tự cấp một **mã thiết bị 256-bit riêng biệt** lưu trong Windows Credential Manager; mọi người dùng được **cách ly hoàn toàn dữ liệu D1 & file R2 theo từng thiết bị** (`owner_id` = SHA-256), tối đa 100 bài chờ đăng/thiết bị, tắt máy tính vẫn tự đăng đúng giờ ngay từ lần cài đầu tiên! (Có nút **Sao chép mã đồng bộ** nếu bạn muốn dùng chung lịch trên 2 máy cá nhân.)
- **Màn hình Intro Animation *Liquid Glass Orb* (`v1.3.1` / `v1.3.2`):** Quả cầu thủy tinh chất lỏng đa sắc tự chuyển động mượt khi mở app (~1.8s, chạy song song khi nạp SQLite, bấm chuột hoặc `ESC` để bỏ qua ngay), tôn trọng `prefers-reduced-motion`, kèm công tắc **Bật/Tắt & Xem lại** trong *Cài đặt → Giao diện & Hệ thống*.
- **Tối ưu trải nghiệm & An toàn vận hành (`v1.3.0`):**
  - **Cài đặt chia 5 tab gọn gàng:** *Tài khoản & Nhóm* | *Mẫu & Hashtag* | *Dịch thuật & Từ điển* | *Cloud 24/7 & Media* | *Giao diện & Hệ thống*.
  - **Bấm trực tiếp lên ảnh Feed để ghim `@user_tag`** trong trình Xem trước trực tiếp (không cần nhập tọa độ X/Y thủ công).
  - **Kéo-thả hoán đổi lịch trên Lưới IG 3×3** để phối màu trang cá nhân như Later / Planoly.
  - **Trung tâm thông báo (`🔔`)** lưu tối đa 50 thông báo gần nhất + badge chưa đọc.
  - **Biểu đồ Insights (`Views / Reach / Saved`)** ngay trên Tổng quan + phím tắt nhanh **`Ctrl+K`** (chuyển nhanh) & **`Ctrl+N`** (tạo bài mới).
  - **Tải lười 4 gói ngôn ngữ (`vi` mặc định, `en`/`ru`/`zh-CN` nạp động)** giúp bundle chính gọn nhẹ dưới **500 kB**.
  - **Cảnh báo Token sắp hết hạn (`< 10 ngày`) & nút Gia hạn tất cả 1 bấm** cho các kênh `INSTAGRAM_LOGIN`.
  - **Thùng rác khôi phục 7 ngày (Soft Delete):** Tránh lỡ tay xóa nhầm bài đã soạn/lên lịch, tự dọn sau 7 ngày.
- **Tự động cập nhật 1 bấm trong ứng dụng (`v1.2.0`):** Tự kiểm tra bản mới trên GitHub Releases khi mở app (hoặc bấm **Kiểm tra & Cập nhật** trong Cài đặt), tải đúng bản `portable` / `setup.exe`, **xác minh header PE (`MZ`) + SHA-256**, tự cài đè và khởi động lại vào phiên bản mới.
- **Trình soạn bài chuẩn Meta Business Suite (`v1.1.0`):**
  - **Giao diện 2 cột Live Preview:** Nhập bên trái, xem trước khung điện thoại **Feed / Reels / Story** cập nhật từng phím gõ bên phải.
  - **Hỗ trợ đăng Tin (`STORIES` 24h)** trên cả máy lẫn **Cloud 24/7**.
  - **Gắn vị trí (`location_id`), Tag người dùng (`user_tags`), SEO ảnh (`alt_text`), Tên âm thanh Reels (`audio_name`).**
  - **Đăng song song Instagram + Facebook Page** (cho luồng `FB / BM`, cần quyền `pages_manage_posts`).
  - **Lên lịch lặp lại (`Recurring`):** Hàng ngày hoặc chọn thứ trong tuần (`T2–CN`).
  - **Tối ưu kéo Instagram Insights:** Không bỏ sót bài cũ khi 1 bài mới trả HTTP `400`, tự fallback `views,reach,saved`, hiển thị rõ mã lỗi gốc từ Meta.
- **Khởi động nhanh & Trợ giúp trực tiếp (`v1.0.0`):**
  - **Checklist 3 bước** ngay trên **Tổng quan** (tự tích xanh khi kết nối IG, thêm bài và lên lịch).
  - **Nút `? Hướng dẫn`** ngay trên thanh tiêu đề (bắt đầu nhanh, chuẩn media, bảng mã lỗi Meta, mẹo thao tác).
  - **Gợi ý sửa lỗi Meta tiếng Việt dễ hiểu** kèm nút hành động 1 bấm ngay cạnh lỗi (`190`, `2207042`, `9004`, `36003`, `9007`, `10`/`200`...).
- **Soạn & Phối bài siêu nhanh (`v1.0.0`):**
  - **Lưới xem trước trang cá nhân IG 3×3 (`Grid Preview`):** Kiểm tra tone màu và ảnh bìa Reels của 9–12 bài sắp đăng trước khi lên lịch.
  - **Sửa hàng loạt (`Bulk Edit`):** Tích 10–50 bài đổi 1 lần tài khoản, chiến dịch, hashtag (thêm/ghi đè), First Comment và ảnh bìa Reels.
  - **Kho mẫu Caption (`Caption Templates`):** Lưu sẵn khung bài bán hàng/CTA/hook Reels (hỗ trợ Spintax `{A|B}` & `{index}`), bấm 1 nút chèn ngay.
  - **Kéo-thả trực tiếp từ Windows Explorer** vào Thư viện media hoặc hộp thoại Tạo bài / Tạo hàng loạt.
  - **Đăng lệch giờ giữa nhiều kênh (`Staggered Posting`):** Tự cộng lệch `+5`/`+10` phút giữa các tài khoản khi tạo bài đa kênh.
  - **Tự căn chuẩn ảnh & video giữ tỉ lệ gốc (`Auto-fit IG`, không cắt mất):** Hỗ trợ cả **ảnh (`JPG/PNG`)** lẫn **video (`MP4/MOV` qua FFmpeg)** với 3 kiểu nền (**Nền mờ / Trắng / Đen**) và tùy chọn video (**Giữ nguyên tỉ lệ gốc** hoặc **Khung Reels `9:16` `1080×1920`**), từ `v1.6.0` giữ nguyên tên gốc và tự xóa thay thế tệp gốc an toàn sau khi căn chuẩn thành công; toàn bộ khung xem trước trong app hiển thị `object-contain` không cắt ảnh/video.
- **Tauri 2 + Rust Backend + SQLite WAL:** Dung lượng nhẹ, tiêu thụ RAM thấp, tách nhỏ từng trang (`React.lazy` + `Suspense`) mở app siêu nhanh, giao diện **co giãn chuẩn từ `1024×700` đến `1920px+`** (căn giữa cân đối, không chèn ép hay trống trải), thu nhỏ xuống System Tray vẫn chạy lịch nền.
- **Lịch Đám mây 24/7 Pro (Tắt máy vẫn tự đăng):** Công tắc **Tự đẩy lên Cloud luôn khi bấm Áp dụng lịch**, hỗ trợ **Reels nặng tối đa 300 MB** qua R2 Multipart Upload (`10 MiB`/phần), **Dời lịch** & **Thử lại** trực tiếp trên bảng Cloud, mã hóa token **AES-256-GCM** và tự xóa token + file R2 ngay sau khi đăng xong hoặc hủy.
- **Dịch đa thị trường & Bán hàng Indonesia (`VI → ID / EN / TH / MS`):**
  - Đóng gói nhiều dòng thông minh (`MyMemory` 420B, `Google Cloud v2` 4.500B, `LibreTranslate` 4.000B, `AI` 10.000B), bộ nhớ đệm chunk, retry tự động, thanh tiến trình trực tiếp, cảnh báo vượt giới hạn 2.200 ký tự Instagram.
  - **Từ điển thuật ngữ bán hàng (Glossary)** cài sẵn (`freeship → gratis ongkir`, `chốt đơn → checkout sekarang`, `ib shop → DM admin`), tùy chọn phân biệt hoa/thường (`Aa`) và phạm vi ngôn ngữ.
  - **1 bài Việt → Tự tạo thêm bản dịch song song** ngay khi **Tạo bài** hoặc **Tạo hàng loạt**.
  - Dịch tách nhánh **Spintax `{A|B}`** (cả phẳng lẫn lồng nhau, giữ nguyên `{index}`, `#hashtag`, `@mention`, URL) trên **mọi engine** kể cả bản miễn phí.
  - Dùng chuẩn mã ISO **`ms`** cho tiếng Malaysia (Malay), kèm preset 1 bấm cho **OpenAI / Google Gemini / Groq / Ollama (Local)**.
- **Đa tài khoản, Nhóm tài khoản & 2 Phương án kết nối (`FB / BM` & `IG Độc lập`):**
  - **Phương án 1:** Kết nối IG đã gắn **Facebook Page / Business Manager** (1-Click Relay, OAuth thủ công hoặc System User Token BM).
  - **Phương án 2:** Kết nối **IG Creator/Business Độc lập** không cần Facebook Page hay BM (1-Click Instagram Relay hoặc dán trực tiếp token `IGAA...`).
  - **Nhóm / Thẻ tài khoản (`Account Groups`):** Gom nhóm theo thị trường (`Team VN`, `Team Indo`, `Reels Test`) để tích chọn cả nhóm trong **1 bấm**.
  - Lưu bảo mật token tách biệt từng kênh trong **Windows Credential Manager**.
- **Quản lý bài đăng, Bình luận đầu & Ảnh bìa Reels:**
  - Tối đa **100 bài/chiến dịch** (không chặn hay hiển thị hạn mức `X/100` cục bộ trong app; nếu máy chủ Meta trả mã `2207042`, app báo rõ lỗi gốc).
  - Hỗ trợ `IMAGE`, `REELS`, `CAROUSEL` (tối đa 10 tệp), **tự đăng bình luận đầu tiên (`first_comment`)** trên cả máy và Cloud, **chọn ảnh bìa Reels (`cover_url` / `thumb_offset`) có thanh kéo xem trước frame video trực tiếp** ở **Tạo bài / Sửa bài / Tạo hàng loạt**, **Kho Hashtag theo thị trường (`VN`/`ID`/`GLOBAL`)**, biến thể `{A|B}` & `{index}`, và xem trước đúng `@username` thật.
- **Lịch trực quan Tuần / Tháng & Instagram Insights:**
  - Kéo-thả thẻ bài sang ngày khác trên **Lịch trực quan (Tuần / Tháng)** để dời lịch tức thì (giữ nguyên giờ đăng cũ).
  - Thẻ **Instagram Insights** ngay trên **Tổng quan** kéo `views`, `reach`, `likes`, `comments`, `saved`, `shares` từ Meta Graph API v21+ (tự fallback sang `likes`/`comments` nếu chưa có quyền `instagram_manage_insights`).
- **Thư viện ảnh/video & Tự báo cập nhật:**
  - Phân tích `JPG`, `JPEG`, `PNG`, `MP4`, `MOV` bằng Rust (`image` + ISO BMFF MP4 parser), sinh thumbnail nội bộ, thay media không mất caption.
  - **In-app Update Checker** tự kiểm tra tag mới nhất trên GitHub Releases khi mở app (qua lệnh Rust giữ nguyên CSP chặt).
- **Trung tâm đăng bài & Chế độ an toàn (Safe Mode):**
  - Chạy **Kiểm tra thử** trước khi đăng thật; bật/tắt **Chế độ an toàn** tự giãn **90–180 giây/bài** (hoặc tắt để tự chỉnh từ `0` giây); hỗ trợ **Bắt đầu / Tạm dừng / Tiếp tục / Dừng hẳn / Thử lại bài lỗi**, idempotency chống đăng trùng, xuất báo cáo CSV/JSON.
- **Đa ngôn ngữ & Giao diện Sáng/Tối:** **Tiếng Việt**, **English**, **Русский**, **简体中文** (kèm cờ quốc gia trong Cài đặt).

---

## Hướng dẫn cài đặt (Người dùng cuối)
1. Tải **1 trong 3 file** từ trang **GitHub Releases (`v1.8.0`)**:
   - `instagram-bulk-publisher.exe` (chạy trực tiếp không cần cài đặt).
   - `Instagram.Bulk.Publisher_1.8.0_x64-setup.exe` (bộ cài đặt NSIS tạo shortcut Desktop/Start Menu).
   - `Instagram.Bulk.Publisher_1.8.0_x64_en-US.msi` (bộ cài đặt MSI).
2. Không cần cài Node.js, Rust hay bất kỳ công cụ lập trình nào.

---

## Hướng dẫn sử dụng nhanh
Xem toàn bộ hướng dẫn từng bước bằng tiếng Việt tại: [HUONG_DAN_SU_DUNG.md](HUONG_DAN_SU_DUNG.md).

### 1. Kết nối Instagram & Nhóm tài khoản
- Mở **Tổng quan** hoặc **Cài đặt** → chọn **Phương án 1 (`FB / BM`)** hoặc **Phương án 2 (`IG Độc lập`)**.
- Vào **Cài đặt → Nhóm / Thẻ tài khoản** để gom nhóm các `@username` theo thị trường (`Team VN`, `Team Indo`...) phục vụ tích chọn 1 bấm.

### 2. Dịch đa thị trường (`VI → ID / EN / TH / MS`)
- Vào **Dịch VI → ID** để dịch đơn (`Ctrl+Enter`) hoặc hàng loạt tối đa 50 đoạn (ngăn cách bằng `---` hoặc dòng trống).
- Chỉnh **Từ điển thuật ngữ bán hàng (Glossary)** và **Kho Hashtag thị trường (`VN`/`ID`/`GLOBAL`)** trong **Cài đặt**.
- Khi **Tạo bài** hoặc **Thêm nhiều bài hàng loạt**, tích **Tự tạo thêm bản dịch song song** để tạo kèm bản dịch cho kênh nước ngoài.

### 3. Đăng ngay (Instant Publishing)
1. **Đăng lẻ 1 bài ngay lập tức:** bấm nút **Đăng ngay** trực tiếp trên dòng bài chưa đăng ở **Quản lý bài đăng**, **Trung tâm đăng bài** hoặc **Lên lịch đăng → Lên lịch từng bài** (chạy ngay với 0 giây chờ).
2. **Đăng hàng loạt (1–100 bài):** chọn các bài từ **Quản lý bài đăng** hoặc vào thẳng **Trung tâm đăng bài**.
3. Bấm **Kiểm tra thử** để mô phỏng lỗi media, độ dài caption, hashtag và kết nối.
4. Giữ **Chế độ an toàn** **Bật** (`90–180 giây/bài`) hoặc tắt để tùy chỉnh thời gian nghỉ, rồi nhấn **Bắt đầu đăng bài**.

### 4. Lên lịch tự động (Trên máy & Cloud 24/7)
1. Vào **Lên lịch đăng → Lên lịch hàng loạt** (chọn 1–100 bài, giờ bắt đầu, khoảng cách, giờ nghỉ, ngày nghỉ).
2. Bật công tắc **Tự đẩy lên Cloud luôn khi bấm Áp dụng lịch** *(đã tự kích hoạt sẵn, không cần nhập key)* để tắt máy Windows vẫn tự đăng đúng giờ.
3. Dùng tab **Lịch trực quan (Tuần / Tháng)** để kéo-thả đổi ngày nhanh, và tab **Lịch Đám mây** để dời lịch, thử lại hoặc hủy bài trên Cloud.

### 5. Quản lý Thư viện ảnh & video
- Lọc nhanh theo tên/đường dẫn, loại tệp (`Ảnh` / `Video`) hoặc trạng thái (`Hợp lệ` / `Cảnh báo` / `Không đạt` / `Mất tệp` / `Đã đăng`).
- Các ảnh/video đã gắn vào bài xuất bản thành công sẽ tự hiện tag **`Đã đăng`** (hoặc **`Đã đăng ×N`**) ở **góc trên bên phải** thẻ và được thống kê ngay trên thanh tổng hợp.
- Tích ô checkbox trên từng thẻ hoặc bấm **Chọn tất cả / Bỏ chọn hết** rồi nhấn **Xóa đã chọn (X)** để gỡ hàng loạt khỏi thư viện SQLite (giữ nguyên tệp gốc trên máy, bỏ qua an toàn các tệp đang gắn vào bài đăng).
- Bấm **Kiểm tra tệp lỗi** để quét lại, tạo thumbnail còn thiếu cho video MP4/MOV và **tự căn chuẩn tuần tự từng ảnh/video một** theo chuẩn Instagram (hiển thị thanh tiến trình trực tiếp & nút **Dừng**; giữ nguyên tên tệp và xóa bản gốc để thay thế an toàn sau khi căn chuẩn thành công).

### 6. Sao lưu & Phục hồi dữ liệu
- Vào **Cài đặt → Sao lưu & Phục hồi dữ liệu** để xuất/phục hồi snapshot SQLite `.sqlite` (không xuất mã bí mật; đổi máy mới chỉ cần đăng nhập lại 1 lần).

### 7. Tài liệu chi tiết khác
- Cấu hình Meta API & Media Adapter: [docs/META_API_SETUP.md](docs/META_API_SETUP.md) • [config.example.json](config.example.json)
- Lịch sử thay đổi chi tiết: [CHANGELOG.md](CHANGELOG.md)

---

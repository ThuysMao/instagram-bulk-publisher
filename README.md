# Instagram Bulk Publisher (Windows Desktop v0.4.0)

Phát triển bởi **ThuysMao** • Website: [thuysmao.com](https://thuysmao.com) • Copyright © 2026 ThuysMao.

Phần mềm Windows giúp quản lý, kiểm tra, dịch **Việt → Indonesia**, lên lịch **Đám mây 24/7 (tắt máy vẫn tự đăng)** và tự động đăng bài hàng loạt (**1–100 bài/chiến dịch**) lên **nhiều tài khoản Instagram Professional cùng lúc** qua API chính thức của Meta — hỗ trợ cả **Instagram đã kết nối Facebook Page / BM** và **Instagram Độc lập (không cần Facebook Page / BM)**.

---

## Tải về & Chạy ngay (Windows x64)

Chọn **1 trong 3 file** ngay trong thư mục này (hoặc tải từ [GitHub Releases v0.4.0](https://github.com/ThuysMao/instagram-bulk-publisher/releases/tag/v0.4.0)):

| File | Cách dùng | Dung lượng |
|---|---|---|
| [**instagram-bulk-publisher.exe**](https://github.com/ThuysMao/instagram-bulk-publisher/raw/main/instagram-bulk-publisher.exe) | **Bản Portable:** Tải về và nhấn đúp chạy ngay, không cần cài đặt | 20.87 MiB |
| [**Instagram.Bulk.Publisher_0.4.0_x64-setup.exe**](https://github.com/ThuysMao/instagram-bulk-publisher/raw/main/Instagram.Bulk.Publisher_0.4.0_x64-setup.exe) | **Bộ cài đặt NSIS:** Cài đặt nhanh, tạo shortcut Desktop & Start Menu | 6.83 MiB |
| [**Instagram.Bulk.Publisher_0.4.0_x64_en-US.msi**](https://github.com/ThuysMao/instagram-bulk-publisher/raw/main/Instagram.Bulk.Publisher_0.4.0_x64_en-US.msi) | **Gói cài đặt MSI:** Dành cho cài đặt chuẩn Windows Installer | 9.26 MiB |

> Không cần cài thêm Node.js, Rust hay công cụ lập trình. Nếu dùng **bản Portable** (`instagram-bulk-publisher.exe`), chỉ cần tải về là chạy trực tiếp.

### Mã kiểm tra SHA-256
- `instagram-bulk-publisher.exe`: `7AD7A0E12FD0D02CAF4DB26598A75E46BF10447A8C160FBA0CCF2DA0E6EF4ABF`
- `Instagram.Bulk.Publisher_0.4.0_x64-setup.exe`: `40E59F37AC831D22A2B7E599341B3D5DC19769B72451EC9F40A9A387338E0803`
- `Instagram.Bulk.Publisher_0.4.0_x64_en-US.msi`: `3DAE0773A57205CA3FAC86B779751B862D1FD5AE6031F936A09AD94FA5443A12`

---

## Tính năng nổi bật (v0.4.0)
- **Lịch Đám mây 24/7 (Tắt máy vẫn tự đăng):** Đẩy bài đã hẹn lên Cloudflare Worker Cron + D1 + R2 riêng; token Instagram được mã hóa **AES-256-GCM**, tự đăng mỗi phút kể cả khi đã thoát ứng dụng hoặc tắt máy Windows, và xóa ngay token + tệp media sau khi đăng xong.
- **Dịch văn bản Việt → Indonesia nâng cao cho bài đăng dài (`VI → ID`):** Trang chuyên dụng **Dịch Việt → Indo** (dịch đơn & hàng loạt tối đa 50 đoạn, đóng gói nhiều dòng thông minh, cache chống dịch lặp, retry tự động, thanh tiến trình trực tiếp, giữ nguyên `#hashtag`/`@mention`/URL/`{index}`, cảnh báo vượt 2.200 ký tự Instagram), nút **Dịch VI → ID** 1 bấm ngay khi tạo/sửa bài kèm hoàn tác, và preset AI (**OpenAI**, **Gemini**, **Groq**, **Ollama Local**).
- **Song song 2 Phương án kết nối (`FB / BM` và `IG Độc lập`):** Hỗ trợ đầy đủ cả Instagram đã nối Facebook Page / BM và Instagram Professional đứng độc lập không cần FB/BM.
- **Đa ngôn ngữ kèm cờ quốc gia & Việt hóa 100%:** **Tiếng Việt**, **English**, **Русский**, **简体中文**; giao diện Sáng mặc định & Tối.
- **Chế độ an toàn (chống spam), Spintax & Excel/CSV:** Tự giãn 90–180 giây/bài (có thể tắt để tùy chỉnh từ `0` giây), hỗ trợ 1–100 bài/chiến dịch và đồng bộ nhiều tài khoản.

---

## Hướng dẫn & Bản quyền
- Xem hướng dẫn chi tiết từng bước tại: [HUONG_DAN_SU_DUNG.md](HUONG_DAN_SU_DUNG.md)
- **Copyright © 2026 ThuysMao** • Website: [thuysmao.com](https://thuysmao.com)
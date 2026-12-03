# Instagram Bulk Publisher (Windows Desktop v0.3.2)

Phần mềm Windows giúp quản lý, kiểm tra, lên lịch và tự động đăng bài hàng loạt (**1–100 bài/chiến dịch**) lên **nhiều tài khoản Instagram Professional cùng lúc** qua API chính thức của Meta.

---

## Tải về & Chạy ngay (Windows x64)

Chọn **1 trong 3 file** ngay trong thư mục này (hoặc tải từ [GitHub Releases v0.3.2](https://github.com/ThuysMao/instagram-bulk-publisher/releases/tag/v0.3.2)):

| File | Cách dùng | Dung lượng |
|---|---|---|
| [**instagram-bulk-publisher.exe**](https://github.com/ThuysMao/instagram-bulk-publisher/raw/main/instagram-bulk-publisher.exe) | **Bản Portable:** Tải về và nhấn đúp chạy ngay, không cần cài đặt | 19.9 MiB |
| [**Instagram.Bulk.Publisher_0.3.2_x64-setup.exe**](https://github.com/ThuysMao/instagram-bulk-publisher/raw/main/Instagram.Bulk.Publisher_0.3.2_x64-setup.exe) | **Bộ cài đặt NSIS:** Cài đặt nhanh, tạo shortcut Desktop & Start Menu | 6.60 MiB |
| [**Instagram.Bulk.Publisher_0.3.2_x64_en-US.msi**](https://github.com/ThuysMao/instagram-bulk-publisher/raw/main/Instagram.Bulk.Publisher_0.3.2_x64_en-US.msi) | **Gói cài đặt MSI:** Dành cho cài đặt chuẩn Windows Installer | 8.78 MiB |

> Không cần cài thêm Node.js, Rust hay công cụ lập trình. Nếu dùng **bản Portable** (`instagram-bulk-publisher.exe`), chỉ cần tải về là chạy trực tiếp.

### Mã kiểm tra SHA-256
- `instagram-bulk-publisher.exe`: `6C4A1E710610533D5EA9B89C5E2026D1FF3857847EA8E71EB79D10A0AE955401`
- `Instagram.Bulk.Publisher_0.3.2_x64-setup.exe`: `0372F4DC9A0A661E82B35B8F387EB466B3314F556CC7F2037C3C39DF997091C2`
- `Instagram.Bulk.Publisher_0.3.2_x64_en-US.msi`: `8108960C3496CDB34C35AF27ABB1AE42AC38F0AB8A97B9E2F16A33A673EAD6DC`

---

## Tính năng nổi bật (v0.3.2)
- **Nút bật/tắt Chế độ an toàn (Safe Mode):** Mặc định **Bật** — tự động giãn **90–180 giây** ngẫu nhiên giữa mỗi bài để tránh Meta phát hiện spam và khóa tài khoản; có thể **Tắt** để tự chỉnh delay từ **0 giây** trở lên ngay trên **Publishing Center** hoặc **Settings**.
- **Giao diện Sáng mặc định & Tùy chọn Sáng / Tối:** Tùy chỉnh nhanh trong **Cài đặt → Giao diện & Tùy chọn vận hành**.
- **Đa tài khoản Instagram & Đăng nhập 1-Click:** Kết nối nhiều tài khoản Instagram Professional cùng lúc; giữ token tách biệt an toàn trong **Windows Credential Manager**.
- **Tạo bài đơn / Hàng loạt 1–100 bài / Import Excel & CSV:** Tích chọn tài khoản muốn đăng cho từng bài, hỗ trợ Spintax `{Câu A|Câu B}`, Kho Hashtag mẫu và Carousel tối đa 10 ảnh/video.
- **Kiểm tra Dry Run & Lịch tự động:** Mô phỏng kiểm tra quota/caption/file trước khi đăng; hỗ trợ Scheduler chạy ngầm ở System Tray và khôi phục bài quá hạn.

---

## Hướng dẫn sử dụng
Xem hướng dẫn chi tiết từng bước tại: [HUONG_DAN_SU_DUNG.md](HUONG_DAN_SU_DUNG.md)
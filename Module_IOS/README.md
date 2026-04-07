# Module_IOS — Shadowrocket / Surge (style)

Repository chứa cấu hình module (`.sgmodule`), profile đầy đủ (`.conf`), script (`js/`) và trang `index.html` để copy link cài đặt nhanh.

## Cấu trúc thư mục

| Đường dẫn | Mô tả |
|-----------|--------|
| `All_In_One.sgmodule` | Module gộp — import vào Shadowrocket (tab **Cấu hình** → **+** → dán URL **raw**). |
| `All_In_One.conf` | Profile đầy đủ kèm `[General]` — dùng khi cần file cấu hình hoàn chỉnh thay vì chỉ module. |
| `shadowrocket_basic.conf` | Mẫu Shadowrocket; `update-url` trỏ tới bản **raw** trên GitHub để cập nhật tự động đúng định dạng. |
| `modules/*.sgmodule` | Module lẻ (Locket, BeautyPlus, Camera360, …). |
| `js/` | Script `script-path` được trỏ từ các dòng `[Script]`. |
| `assets/` | Ví dụ: `locket.mobileconfig`. |

**Lưu ý URL:** Khi thêm cấu hình từ GitHub, luôn dùng link **raw** (vd: `https://raw.githubusercontent.com/.../refs/heads/main/...`), không dùng trang `github.com/.../blob/...` — ứng dụng cần nội dung text thuần, không phải HTML.

## Cài đặt nhanh (Shadowrocket)

1. Cài **Shadowrocket** từ App Store (khu vực hỗ trợ ứng dụng).
2. Cài **chứng chỉ MITM** và bật tin cậy (Cài đặt → Giới thiệu về máy này → chứng chỉ CA). Nhiều rule script chỉ chạy khi giải mã HTTPS hợp lệ.
3. Tab **Cấu hình** → **+** → dán một trong các link raw:
   - [Locket module](https://raw.githubusercontent.com/duyvinh09/Module_IOS/refs/heads/main/modules/Locket_duyvinh09.sgmodule)
   - [All In One module](https://raw.githubusercontent.com/duyvinh09/Module_IOS/refs/heads/main/All_In_One.sgmodule)
4. Tab **Nhà** → bật kết nối.

## Khác biệt `.conf` và `.sgmodule`

- **`.conf`**: có thể gồm `[General]`, `[Proxy]`, `[Rule]` đầy đủ; phù hợp làm profile chính.
- **`.sgmodule`**: thường chỉ thêm `[Rule]` / `[Script]` / `[MITM]` / … để gộp vào cấu hình hiện có; `hostname = %APPEND%, ...` giữ hostname MITM cũ và nối thêm domain mới.

## `.sgmodule` nhỏ — chuẩn MITM

Trong các file dưới `modules/`, dòng MITM dùng dạng:

```text
hostname = %APPEND%, example.com
```

(`%APPEND%` và hostname đầu tiên phải có **dấu phẩy** ở giữa để khớp cách Surge/Shadowrocket gộp cấu hình.)

## Xử lý sự cố

| Hiện tượng | Gợi ý |
|------------|--------|
| Import báo lỗi hoặc nội dung lạ | Kiểm tra lại URL — phải là **raw**, không phải trang blob GitHub. |
| Script không chạy | Bật MITM, cài và **tin cậy** chứng chỉ; kiểm tra domain nằm trong `hostname` của `[MITM]`. |
| Cấu hình cũ tự cập nhật sai | `update-url` trong `.conf` phải trỏ tới file `.conf` **raw** trên GitHub. |

## Ghi chú bảo mật

- Chỉ đăng nhập Apple ID **trong App Store** nếu bạn dùng tài khoản thứ ba để tải app; tránh đăng nhập iCloud/“Cài đặt” bằng tài khoản dùng chung.
- Bật MITM nghĩa là proxy có thể xem lưu lượng HTTPS của domain được khai báo; chỉ dùng cấu hình từ nguồn bạn tin tưởng.

---

Chúc bạn cấu hình thành công.

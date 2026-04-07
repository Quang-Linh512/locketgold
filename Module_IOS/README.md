# Module_IOS — Shadowrocket

Repo GitHub: [Quang-Linh512/locketgold](https://github.com/Quang-Linh512/locketgold)

## Link raw — copy dán vào Shadowrocket

Mở **Shadowrocket** → tab **Cấu hình** → **+** → dán **một** URL dưới đây (toàn bộ một dòng).

| Dùng cho | URL raw |
|----------|---------|
| **Module All-in-One** (khuyến nghị) | `https://raw.githubusercontent.com/Quang-Linh512/locketgold/refs/heads/main/Module_IOS/All_In_One.sgmodule` |
| **Profile đầy đủ** `.conf` | `https://raw.githubusercontent.com/Quang-Linh512/locketgold/refs/heads/main/Module_IOS/All_In_One.conf` |
| **Chỉ Locket** (module nhỏ) | `https://raw.githubusercontent.com/Quang-Linh512/locketgold/refs/heads/main/Module_IOS/modules/Locket_duyvinh09.sgmodule` |
| Mẫu `shadowrocket_basic.conf` | `https://raw.githubusercontent.com/Quang-Linh512/locketgold/refs/heads/main/Module_IOS/shadowrocket_basic.conf` |

**Mở nhanh (1 chạm):** trong trình duyệt iPhone mở file [`index.html`](./index.html) đã host hoặc mở repo trên GitHub và dùng nút copy trong trang tĩnh nếu bạn deploy `index.html`.

Sau khi import: **Nhà** → bật VPN. Đảm bảo đã bật **MITM / chứng chỉ tin cậy** nếu dùng script HTTPS.

---

## Cấu trúc thư mục

| Đường dẫn | Mô tả |
|-----------|--------|
| `All_In_One.sgmodule` | Module gộp — import bằng URL raw ở bảng trên. |
| `All_In_One.conf` | Profile có `[General]` + script; import như cấu hình đầy đủ. |
| `shadowrocket_basic.conf` | Mẫu Shadowrocket; `update-url` trỏ bản raw trên repo này. |
| `modules/*.sgmodule` | Module lẻ. |
| `js/` | Script được `script-path` trỏ tới cùng repo (`.../locketgold/.../Module_IOS/js/...`). |
| `assets/` | Ảnh, `locket.mobileconfig`, v.v. |

**Lưu ý URL:** Luôn dùng `raw.githubusercontent.com/.../refs/heads/main/...`, **không** dùng trang `github.com/.../blob/...`.

## `.conf` và `.sgmodule`

- **`.conf`**: thường là profile chính (có `[General]`, rule, script…).
- **`.sgmodule`**: gói thêm rule/script/MITM; `hostname = %APPEND%, ...` để nối domain MITM với cấu hình hiện có.

## Xử lý sự cố

| Hiện tượng | Gợi ý |
|------------|--------|
| Import lỗi / ra HTML | URL phải là **raw**, kiểm tra đúng repo và nhánh `main`. |
| Script không chạy | Bật MITM và **tin cậy** chứng chỉ CA trong Cài đặt iOS. |
| Sửa local nhưng iPhone vẫn cũ | `git push` lên GitHub; trên Shadowrocket kéo làm mới / tải lại cấu hình. |

## Ghi chú bảo mật

Chỉ tin cấu hình từ nguồn bạn kiểm soát. MITM có thể đọc HTTPS cho domain đã khai báo.

---

Chúc bạn cấu hình thành công.

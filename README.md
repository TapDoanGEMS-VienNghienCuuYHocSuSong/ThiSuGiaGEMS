# Hệ Thống Thi Cuối Khóa Sứ Giả GEMS v3.0 (GitHub Pages + Google Apps Script)

## 1. Cấu trúc tệp
- `index.html`: Giao diện thi chính chạy trực tiếp trên GitHub Pages (đã triệt tiêu hoàn toàn lỗi dính màu 2 đáp án & lỗi tự chọn đáp án trên iPhone/Zalo).
- `config.js`: File cấu hình duy nhất chứa đường dẫn Apps Script `/exec`.
- `404.html`: Bộ định tuyến link mời Đại sứ chuẩn GEMS (`/<repo>/01GEMS/0102DS/ref=...`).
- `assets/logo_gems_goc.png`: Logo GEMS PNG trong suốt nội bộ.
- `data/public_snapshot.json`: Bản lưu nhanh danh sách Đại sứ & cấu hình bài thi.
- `.github/workflows/sync-gems-data.yml`: Tự động đồng bộ danh sách Đại sứ mỗi 15 phút.
- `Backend_ThiSuGia_GEMS_v3.0.gs`: Mã nguồn Google Apps Script gắn vào Google Sheet **KẾT QUẢ THI SỨ GIẢ GEMS** hiện tại.

## 2. Hướng dẫn triển khai nhanh (3 bước)
1. **Cập nhật Apps Script trên Sheet kết quả hiện tại:**
   - Mở Sheet `KẾT QUẢ THI SỨ GIẢ GEMS` → **Tiện ích mở rộng** → **Apps Script**.
   - Dán toàn bộ nội dung `Backend_ThiSuGia_GEMS_v3.0.gs` thay thế mã cũ và bấm **Lưu**.
   - Bấm **Triển khai (Deploy)** → **Quản lý các bản triển khai** → **Chỉnh sửa (hình cây bút)** → chọn **Phiên bản mới** → **Triển khai** (giữ nguyên URL `/exec` cũ, quyền truy cập: *Bất kỳ ai*).
   - Tải lại Google Sheet, mở menu **GEMS** trên thanh công cụ → chọn **1. Cài đặt hệ thống thi v3.0**.
2. **Đưa lên GitHub Pages:**
   - Tạo repository mới trên GitHub (ví dụ `ThiSuGiaGEMS`), tải toàn bộ nội dung trong file ZIP lên (trừ file `.gs` nếu muốn gọn).
   - Nếu URL `/exec` mới khác URL cũ, mở `config.js` dán URL `/exec` mới vào dòng `APPS_SCRIPT_URL`.
   - Vào **Settings → Pages → Branch: main → Save** để bật link GitHub Pages.
3. **Đồng bộ link Email kết quả:**
   - Quay lại Google Sheet → menu **GEMS → 2. Cấu hình link GitHub Pages** → dán link GitHub Pages vừa tạo. Từ đó, nút **Tải kết quả** trong Email gửi học viên sẽ mở thẳng trang GitHub Pages mượt mà trên mọi điện thoại.

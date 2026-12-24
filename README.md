# Hệ Thống Thi Cuối Khóa Sứ Giả GEMS v3.1 (GitHub Pages + Google Apps Script)

## 1. Cập nhật mới ở bản v3.1
- Cập nhật sẵn URL Apps Script mới trong `config.js`: `https://script.google.com/macros/s/AKfycbyjDom_TfhMw2NRZ1aKveLydyOJm18G3GZyO_g7zH4gDj_jk_fPNdi26stqkN31GgVzwA/exec`.
- Gắn mặc định link GitHub Pages `https://tapdoangems-viennghiencuuyhocsusong.github.io/ThiSuGiaGEMS/` vào Backend để Email kết quả & liên kết cũ tự chuyển thẳng về GitHub Pages.
- Bổ sung quy tắc **Mã Sứ giả mới**: `4 số Mã Đại sứ (VD: 0310) + SG + Họ tên viết liền không dấu` (VD: `0310SGPHAMTHIHONGGIANG`) song song với quy tắc cũ 2 số nhóm tổng (`03SG...`) trong `404.html`, `index.html` và `Backend_ThiSuGia_GEMS_v3.1.gs`.

## 2. Cấu trúc tệp tải lên GitHub (`ThiSuGiaGEMS`)
- `index.html`: Giao diện thi chính chạy trực tiếp trên GitHub Pages.
- `config.js`: Cấu hình URL Apps Script `/exec` mới nhất.
- `404.html`: Bộ định tuyến link mời Đại sứ / Sứ giả chuẩn GEMS.
- `assets/logo_gems_goc.png`: Logo GEMS PNG trong suốt.
- `data/public_snapshot.json`: Bản lưu nhanh danh sách Đại sứ & cấu hình bài thi.
- `.github/workflows/sync-gems-data.yml`: Tự động đồng bộ danh sách Đại sứ mỗi 15 phút.
- `Backend_ThiSuGia_GEMS_v3.1.gs`: Mã nguồn Google Apps Script gắn vào Sheet **KẾT QUẢ THI SỨ GIẢ GEMS** (không cần tải tệp này lên GitHub nếu muốn gọn repo).

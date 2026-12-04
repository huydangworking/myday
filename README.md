# Thời gian biểu cá nhân (PWA)

Ứng dụng thời gian biểu nhẹ, ưu tiên điện thoại Android, có thể cài lên màn hình chính và sử dụng offline sau khi mở lần đầu khi có mạng.

## Cách dùng nhanh

1. Giải nén thư mục.
2. Đưa toàn bộ nội dung thư mục lên một nơi lưu trữ web có HTTPS, ví dụ GitHub Pages.
3. Mở địa chỉ website bằng Chrome trên điện thoại Android.
4. Chọn menu Chrome (⋮) → **Cài đặt ứng dụng** hoặc **Thêm vào màn hình chính**.
5. Mở ứng dụng từ biểu tượng mới tạo.

> Không mở `index.html` trực tiếp bằng trình quản lý tệp để mong cài PWA. PWA cần chạy qua HTTPS hoặc localhost để service worker hoạt động.

## Đưa lên GitHub Pages

1. Tạo repository GitHub mới hoặc dùng repository đang có.
2. Upload toàn bộ file trong thư mục này lên thư mục gốc của repository (đặc biệt cần `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`).
3. Vào **Settings → Pages**.
4. Ở **Build and deployment**, chọn **Deploy from a branch**.
5. Chọn branch `main` và folder `/ (root)`, sau đó Save.
6. Chờ GitHub tạo website, rồi mở đường dẫn Pages được hiển thị trong phần Pages.

Nếu repository là project site, các đường dẫn trong ứng dụng đã dùng dạng tương đối (`./`) để hỗ trợ chạy dưới đường dẫn thư mục.

## Dữ liệu và sao lưu

- Lịch và công việc được lưu trên thiết bị bằng IndexedDB, có localStorage dự phòng.
- Dùng **Cài đặt → Xuất file** để tải bản sao lưu JSON.
- Khi đổi máy hoặc mất dữ liệu, mở ứng dụng → **Cài đặt → Chọn file** để nhập bản sao lưu.
- Không xóa dữ liệu website/trình duyệt khi chưa xuất file sao lưu.

## Ghi chú

- Lịch mặc định đã được nhập theo nội dung người dùng cung cấp.
- Thứ 5 hiện có cả ngày tập A và ngày tập C vì lịch ban đầu ghi cả hai. Có thể sửa trong Cài đặt.
- Ứng dụng hiện lưu checklist theo từng ngày; việc đánh dấu hoàn thành một ngày không làm thay đổi mẫu lịch.
- Ứng dụng chưa có thông báo đẩy, đồng bộ giữa nhiều thiết bị hoặc tài khoản trực tuyến.

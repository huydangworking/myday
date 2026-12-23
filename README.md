# MyDay – PWA 2.6

Ứng dụng thời gian biểu MyDay dành cho máy tính (web). Mở trực tiếp trên trình duyệt hoặc cài thành cửa sổ riêng trên Chrome/Edge, dùng offline sau khi mở lần đầu khi có mạng.

## Tính năng trong phiên bản 2.0

- Bỏ thanh tiêu đề phía trên gồm biểu tượng T, tên ứng dụng và nút Cài đặt góc phải. Mục Cài đặt vẫn nằm ở thanh điều hướng phía dưới.
- **Sửa một khung giờ cho nhiều thứ:** vào Cài đặt → Lịch mặc định → chọn ngày mẫu → Sửa một khung giờ → chọn các thứ muốn áp dụng.
- **Sao chép lịch một ngày sang nhiều ngày:** chọn ngày mẫu → Sao chép ngày này → chọn các ngày nhận bản sao. Toàn bộ khung giờ và công việc ở lịch mặc định của các ngày được chọn sẽ được thay thế.
- **Chỉnh sửa hàng loạt nhiều khung giờ:** chọn ngày mẫu → Sửa nhiều khung giờ → sửa một hoặc nhiều dòng → chọn các thứ nhận thay đổi. Chỉ các khung có thay đổi mới được áp dụng.
- **Hoàn tác thay đổi hàng loạt:** mỗi lần áp dụng là một thao tác duy nhất; nút Hoàn tác xuất hiện trong 10 giây.
- **Bảo vệ lịch ngoại lệ:** các thao tác sao chép/chỉnh sửa lịch mặc định chỉ thay đổi mẫu theo thứ. Lịch ngoại lệ gắn với ngày cụ thể không bị ghi đè.
- **Cảnh báo chồng lấn:** kiểm tra các khung giờ trùng nhau trong cùng ngày và phần giao nhau của khung qua đêm với ngày kế tiếp. Với thao tác hàng loạt, ứng dụng hỏi xác nhận trước khi lưu nếu phát hiện chồng lấn.
- Thêm một khung giờ vào nhiều thứ cùng lúc.
- Giữ thứ tự công việc bên trong từng khung; hỗ trợ kéo-thả và nút lên/xuống.
- Giữ các tính năng cũ: lịch Ngày/Tuần, việc quan trọng, công việc lặp theo thứ, checklist, tự lưu, sao lưu/khôi phục JSON và sử dụng offline.

## Cách cài đặt

1. Giải nén ZIP.
2. Upload toàn bộ nội dung bên trong thư mục `thoi-gian-bieu-pwa` lên thư mục gốc của repository GitHub Pages hiện tại.
3. Ghi đè các file cùng tên, đặc biệt là `index.html` và `sw.js`.
4. Commit vào branch đang được GitHub Pages sử dụng (thường là `main`).
5. Mở lại website GitHub Pages trên Chrome hoặc Edge. Nếu muốn có cửa sổ riêng, bấm biểu tượng cài đặt ở cuối thanh địa chỉ.

Không cần tạo repository mới hoặc thay đổi URL GitHub Pages.

## Cập nhật từ phiên bản 1.2.3

- Bản 2.0 tiếp tục dùng cùng IndexedDB: `thoi-gian-bieu-db`, object store `app-state`, key `main` và localStorage dự phòng `thoi-gian-bieu-fallback`.
- Không thay đổi cấu trúc dữ liệu chính (`version: 3`, `blankSetupVersion: 1`). Khi mở bản 2.0, ứng dụng đọc dữ liệu hiện có và giữ lại lịch mặc định, lịch ngoại lệ, công việc, checklist và việc quan trọng.
- Không có bước tự động làm trống dữ liệu khi cập nhật lên 2.0.
- Nên vào Cài đặt → Xuất file để tạo bản sao JSON trước khi upload bản mới.
- Không xóa dữ liệu trang web, không xóa dữ liệu Chrome và không gỡ ứng dụng trong quá trình cập nhật.
- Service Worker được nâng cache lên `thoi-gian-bieu-v8`; sau khi deploy, mở lại ứng dụng hoặc tải lại trang. Nếu vẫn thấy giao diện cũ, đóng hẳn ứng dụng rồi mở lại một lần nữa.

## Cách sử dụng quản lý lịch mặc định

### Sửa một khung cho nhiều ngày

1. Mở **Cài đặt** ở thanh điều hướng dưới cùng.
2. Trong **Lịch mặc định**, chọn thứ đang có khung giờ bạn muốn sửa.
3. Bấm **Sửa** bên cạnh khung giờ.
4. Chọn một hoặc nhiều thứ trong phần **Áp dụng thay đổi cho những ngày nào?**.
5. Chọn **Lưu**.

Ứng dụng tìm khung tương ứng theo mã nhóm đã liên kết hoặc theo giờ bắt đầu/kết thúc hiện tại. Nếu một ngày không có khung tương ứng, ngày đó được bỏ qua và thông báo số khung đã cập nhật/bỏ qua.

### Sao chép toàn bộ lịch của một ngày

1. Chọn thứ làm mẫu trong phần **Lịch mặc định**.
2. Bấm **Sao chép ngày này**.
3. Chọn một hoặc nhiều ngày nhận bản sao.
4. Xác nhận thay thế lịch mặc định của các ngày được chọn.

Thao tác thay thế toàn bộ khung giờ và công việc ở lịch mặc định của ngày nhận bản sao. Lịch ngoại lệ theo ngày cụ thể vẫn giữ nguyên.

### Sửa nhiều khung giờ cùng lúc

1. Chọn thứ làm mẫu.
2. Bấm **Sửa nhiều khung giờ**.
3. Chọn các thứ muốn áp dụng.
4. Sửa giờ bắt đầu, giờ kết thúc hoặc tên của một hay nhiều khung.
5. Bấm **Áp dụng**.

Chỉ khung có thông tin thay đổi mới được cập nhật. Nếu một thứ không có khung tương ứng, ứng dụng sẽ bỏ qua khung đó và báo kết quả.

## Dữ liệu và quyền riêng tư

- Lịch và công việc được lưu trên thiết bị bằng IndexedDB, có localStorage dự phòng.
- Dữ liệu không tự đồng bộ giữa nhiều thiết bị và không được gửi lên máy chủ riêng.
- Dùng **Cài đặt → Xuất file** để tải bản sao lưu JSON.
- Dùng **Cài đặt → Chọn file** để khôi phục bản sao lưu.
- Nếu xóa dữ liệu trình duyệt hoặc dữ liệu website khi chưa sao lưu, dữ liệu cục bộ có thể mất.

## Giới hạn kiểm thử

Cấu trúc HTML và cú pháp JavaScript được kiểm tra tĩnh. Những luồng xử lý chính đã được rà soát bằng logic mã nguồn; môi trường trình duyệt tự động trong phiên này chặn việc mở trang để kiểm thử giao diện tương tác đầy đủ. Vì vậy, chưa xác nhận thao tác thực tế trên điện thoại Android. Sau khi cập nhật, nên thử sao chép một ngày mẫu có ít khung trước và kiểm tra kết quả ở chế độ Tuần.

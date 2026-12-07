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


## Công việc lặp theo thứ (v1.1)

Trong **Cài đặt → Công việc lặp theo thứ**, bạn có thể sửa tên, khung giờ và chọn nhiều ngày cho cùng một công việc. Thay đổi được áp dụng đồng thời lên lịch mặc định của các ngày đã chọn; lịch riêng của một ngày không bị ghi đè. BHA, lịch tập A/B/C và cạo râu đã được đưa vào bộ quản lý này.


## Cập nhật phiên bản

Nếu bạn đã cài bản 1.0, hãy tải bản ZIP mới và upload các file mới đè lên file cũ trong repository (đặc biệt là `index.html` và `sw.js`), sau đó commit. Giữ nguyên đường dẫn GitHub Pages và không cần gỡ ứng dụng. Bản 1.1 tự chuyển lịch mặc định cũ sang bộ quản lý công việc lặp theo thứ; việc quan trọng và dữ liệu lưu trên thiết bị được giữ lại. Các lịch ngoại lệ theo ngày vẫn giữ nguyên như trước. Sau khi GitHub Pages cập nhật, mở lại ứng dụng hoặc tải lại trang để nhận bản mới.


## Phiên bản 1.2

- Tăng thời gian hoàn tác lên 10 giây.
- Tên tuần thay đổi theo tuần đang xem; từng ngày trong tuần hiển thị số khung giờ và số công việc.
- Hiển thị tổng thời lượng dự kiến trong từng khung giờ, thời gian còn trống hoặc phần vượt quá khung giờ.
- Cảnh báo các khung giờ bị chồng lấn.
- Chặn ghi nhận hoàn thành cùng một công việc nhiều lần trong cùng ngày.
- Lịch sử hiển thị đầy đủ ngày/tháng/năm.
- Kiểm tra cấu trúc file JSON trước khi nhập; dữ liệu hiện tại được sao lưu cục bộ trước khi khôi phục.
- Khi nâng cấp dữ liệu cũ, ứng dụng lưu một bản dự phòng trước khi chuyển đổi.
- Bản 1.2 tiếp tục dùng cùng tên IndexedDB và khóa lưu dữ liệu để không tạo kho dữ liệu mới, đồng thời tăng cache service worker để nhận phiên bản mới.

**Cập nhật:** tải các file mới trong ZIP, upload đè `index.html`, `sw.js` và `README.md` lên repository hiện tại rồi commit. Không xóa dữ liệu trang web hoặc dữ liệu ứng dụng trên điện thoại. Trước khi cập nhật, nên xuất file JSON từ bản đang dùng nếu có thể. Sau khi deploy, đóng hẳn ứng dụng rồi mở lại để nhận cache mới.

### Lưu ý an toàn khi cập nhật từ bản 1.1 lên 1.2

- Nên mở bản 1.1 và chọn **Cài đặt → Xuất file** trước khi cập nhật.
- Bản 1.2 tiếp tục dùng kho dữ liệu và khóa lưu hiện tại; không cần xóa hoặc tạo lại repository, website hay dữ liệu Chrome.
- Khi ứng dụng mở lần đầu sau cập nhật, dữ liệu phiên bản cũ được sao lưu cục bộ trước khi nâng cấu trúc dữ liệu.
- Không chọn **Khôi phục lịch mẫu**, không xóa dữ liệu trang web và không gỡ dữ liệu Chrome trong quá trình cập nhật.
- Nếu cần nhập file sao lưu, ứng dụng sẽ kiểm tra file và tạo một bản dự phòng của dữ liệu hiện tại trước khi thay thế.

### Kiểm tra bản 1.2

Đã kiểm tra cú pháp JavaScript, cấu trúc HTML, chuyển đổi dữ liệu mẫu bản cũ, giữ lại việc quan trọng/lịch ngoại lệ/checklist, kiểm tra file sao lưu, tính thời lượng, cảnh báo chồng lấn cùng ngày và qua ngày, tên tuần và dựng HTML các màn hình bằng kiểm thử logic. Chưa xác nhận cài đặt trên điện thoại Android thực tế.


## Bản sửa hiển thị 1.2.1

- Công việc định kỳ **Dùng BHA 2%** được hiển thị ngay sau dòng Skincare trong khung giờ buổi tối, thay vì nằm cuối danh sách.
- BHA vẫn là một dòng riêng, có checkbox và lịch lặp theo thứ riêng; chỉ thứ tự hiển thị thay đổi, không chỉnh sửa hay xóa dữ liệu đã lưu.
- Tăng cache Service Worker để điện thoại nhận bản giao diện mới.

**Cập nhật:** upload đè `index.html`, `sw.js`, `README.md` lên repository GitHub hiện tại và commit. Không xóa dữ liệu trang web hoặc gỡ ứng dụng. Đóng hẳn ứng dụng rồi mở lại sau khi GitHub Pages cập nhật.


## Bản sửa hiển thị 1.2.2 – Tự sắp xếp thứ tự công việc

- Bỏ quy tắc tự động đẩy BHA đến một vị trí cố định. Danh sách công việc trong mỗi khung giờ hiển thị theo đúng thứ tự đã lưu.
- Có thể giữ biểu tượng ⠿ rồi kéo công việc lên/xuống trên điện thoại hoặc máy tính.
- Có nút ↑ và ↓ bên cạnh mỗi công việc làm cách di chuyển thay thế, thuận tiện khi kéo-thả khó thao tác.
- Việc đổi thứ tự áp dụng trong cùng một khung giờ, không kéo công việc sang khung giờ khác.
- Khi lưu, người dùng chọn chỉ áp dụng cho ngày đang xem hoặc lịch mặc định của thứ đó. Với ngày đã có lịch ngoại lệ, xác nhận lưu thay đổi cho ngày hiện tại.
- Khi chỉnh sửa một quy tắc lặp theo thứ, ứng dụng cố gắng giữ vị trí trước đó của công việc trong khung giờ; ngày mới được chọn cũng kế thừa vị trí tương ứng.
- Không thay đổi cấu trúc dữ liệu, IndexedDB, khóa lưu trữ hay định dạng JSON; thứ tự chỉ là thứ tự phần tử trong danh sách tasks.

**Cập nhật:** giải nén ZIP và upload đè `index.html`, `sw.js`, `README.md` lên repository GitHub Pages hiện tại. Không xóa dữ liệu trang web hoặc dữ liệu Chrome. Sau khi deploy, mở lại ứng dụng để nhận cache mới. Nên xuất file JSON trước khi cập nhật như một biện pháp dự phòng thông thường.

### Kiểm tra bản 1.2.2

Đã kiểm tra cú pháp JavaScript, xác nhận không còn hàm tự động sắp xếp BHA, kiểm tra logic kéo trước/sau mục tiêu và nút chuyển lên/xuống, kiểm tra lưu thứ tự ở lịch mặc định/ngày ngoại lệ, kiểm tra bảo toàn vị trí công việc lặp khi đồng bộ quy tắc. Chưa kiểm thử thao tác cảm ứng trên điện thoại Android thực tế.

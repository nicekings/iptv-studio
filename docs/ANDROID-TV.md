# IPTV Studio TV 0.1.5

[Tải APK cài thử](https://github.com/nicekings/iptv-studio/releases/download/tv-v0.1.5/IPTV-Studio-TV-0.1.5.apk) · [Mã SHA-256](https://github.com/nicekings/iptv-studio/releases/download/tv-v0.1.5/IPTV-Studio-TV-0.1.5.apk.sha256)

Bản cài thử dùng cùng chứng chỉ với APK 0.1.3 và 0.1.4 đã phát hành để thử nghiệm. Để giữ dữ liệu, cài đè và giữ nguyên ứng dụng cũ trên TV.

Ứng dụng xem nguồn IPTV cá nhân trên Android TV 7.1 trở lên và Fire TV Stick chạy Fire OS 6 trở lên. APK có thư viện cho ARM 32 bit và 64 bit. Mục tiêu cài thử gồm Fire TV Stick 4K đời 2018, Lite và các đời 4K Max chạy Fire OS. Các mẫu này còn chờ kiểm tra trên máy thật. Các dòng chạy Vega OS cần ứng dụng dành riêng cho Vega. [Tra cứu mẫu thiết bị Amazon](https://developer.amazon.com/docs/device-specs/identify-fire-tv-devices.html)

## Cài trên Android TV

1. Chép **IPTV-Studio-TV-0.1.5.apk** vào USB, cắm vào TV và mở tệp bằng trình quản lý tệp trên TV.
2. Nếu TV yêu cầu quyền cài ứng dụng từ nguồn này, cấp quyền cho trình quản lý tệp vừa dùng rồi chọn **Cài đặt**.
3. Mở **IPTV Studio** trong danh sách ứng dụng. Nếu đã kết nối TV với ADB, có thể dùng lệnh cài ở phần dưới.

## Cài trên Fire TV Stick qua Wi-Fi

1. Cho máy tính và Stick kết nối cùng một mạng. Trên Stick, mở **Settings → My Fire TV → Developer Options** và bật **ADB Debugging**. Với mẫu có mục **Apps from Unknown Sources**, bật mục này để cài thử. Nếu tùy chọn nhà phát triển đang ẩn, mở **My Fire TV → About**, chọn tên thiết bị rồi nhấn nút chọn bảy lần.
2. Xem địa chỉ IP của Stick trong **My Fire TV → About → Network**. Trên máy tính Windows, giải nén Android SDK Platform-Tools, đặt APK cùng thư mục với `adb.exe` rồi mở PowerShell tại đó. [Tải Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)
3. Ví dụ dưới đây dùng địa chỉ `192.168.1.24`. Thay bằng IP thực tế. Sau lệnh kết nối đầu tiên, chọn **Allow** trên TV. Kết quả của lệnh cài phải là **Success**.

```powershell
.\adb.exe connect 192.168.1.24:5555
.\adb.exe devices
.\adb.exe -s 192.168.1.24:5555 install -r .\IPTV-Studio-TV-0.1.5.apk
```

4. Mở **IPTV Studio** trong thư viện ứng dụng. Trên Fire OS có thể mở qua **Settings → Applications → Manage Installed Applications → IPTV Studio → Launch application**. [Hướng dẫn ADB của Amazon](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

## Thêm nguồn và xem

Điền **Tên nguồn (tùy chọn)** để phân biệt các nguồn. Để trống để dùng tên máy chủ. Muốn đổi tên, vào **Nguồn → Sửa**, sửa tên rồi chọn **Lưu thay đổi**. Chỉ đổi tên thì không cần kết nối lại.

- Chọn **M3U** rồi nhập URL danh sách, hoặc chọn **Xtream** rồi nhập URL máy chủ, tên đăng nhập và mật khẩu. Có thể nhập thêm URL XMLTV hoặc XMLTV gzip. Chọn **Kết nối và lưu**.
- Dùng các phím mũi tên và **OK** để nhập trên bàn phím TV. Nhấn **Back** để đóng bàn phím rồi nhấn **Xuống** để sang ô tiếp theo. Lần mở sau, ứng dụng dùng lại nguồn gần nhất. Vào **Nguồn** để chuyển, thêm, sửa, xóa hoặc làm mới. Khi đang kiểm tra nguồn, nhấn Back để hủy và giữ thư viện đang dùng.
- Trong **Trực tiếp**, mở **Tất cả nhóm**, di chuyển lên ô **Tìm nhóm** (hoặc nhấn Phải từ một nhóm), nhấn OK và nhập tên. Có thể gõ không dấu. Chọn một nhóm để lọc kênh. **Tìm kiếm** trên thanh công cụ tìm theo tên kênh. Nút **▦** chuyển giữa Chi tiết, Danh sách gọn và Lưới 3 cột. Nhấn **Phải** từ dòng kênh để tới **Xem kênh**, sau đó nhấn **Phải** đến ngôi sao để thêm vào **Yêu thích**. Khi nguồn có lịch khớp mã kênh, di chuyển tới kênh để xem chương trình đang chiếu và tiếp theo theo giờ của TV.
- Trong **Phim** và **Phim bộ**, dùng mũi tên trái/phải để duyệt thẻ. Khi nguồn đã được lưu ở bản cũ, chọn **Nguồn → Làm mới nguồn hiện tại** để lấy ảnh bìa và logo do nguồn cung cấp. Mục thiếu ảnh sẽ hiển thị chữ viết tắt.
- Khi xem kênh toàn màn hình, **Lên/Xuống** đổi kênh trong danh sách đang xem, **OK** mở điều khiển và **Back** quay lại kênh đang chọn. Trong **Phim bộ**, chọn bộ phim, mùa rồi tập. Mục **Xem tiếp** lưu tiến độ phim và từng tập.
- Nút **cờ Việt Nam hoặc cờ Vương quốc Anh** kèm chữ **Tiếng Việt** hoặc **English** ở cuối thư viện hoặc góc trên của màn hình nguồn đổi ngôn ngữ. Mỗi nguồn có danh mục, mục yêu thích và tiến độ riêng. Khả năng giải mã video và âm thanh phụ thuộc thiết bị.
- Nếu làm mới nguồn thất bại, nhấn **Back** để duyệt danh mục đã lưu. Phát nội dung trực tuyến vẫn cần kết nối với máy chủ của nguồn.

## Xem khi đường truyền chập chờn

- Nếu phát trực tiếp bị gián đoạn, chờ thông báo **Đang kết nối lại…**. Ứng dụng có thể mở lại luồng hoặc đổi giữa MPEG-TS và HLS của cùng kênh Xtream. Sau khi một định dạng phát ổn định, lần mở kênh sau sẽ ưu tiên định dạng đó.
- Khi đã vào được kênh, ứng dụng theo dõi khung hình. Nếu hình ngừng tiến khoảng 12 giây, ứng dụng thử phục hồi dù tiếng còn phát. Lần mở đầu có thể mất lâu hơn. Tạm dừng bằng remote sẽ dừng việc kiểm tra đứng hình.
- Nếu thấy **Thử lại**, nhấn **OK** để bắt đầu lượt thử mới. Khi bảng điều khiển đóng, dùng **Lên/Xuống** để chuyển kênh. **Back** thoát phát và dừng các lượt thử đang chờ.
- Nếu mạng không đủ tốc độ duy trì hình ảnh, chọn phiên bản HD hoặc SD khác của kênh nếu nguồn có cung cấp. Đổi giữa MPEG-TS và HLS có thể vẫn dùng cùng tốc độ dữ liệu. Với tài khoản giới hạn một luồng, đóng phiên phát ở thiết bị khác trước khi xem.

## Cập nhật và khôi phục nguồn

- Khi mở ứng dụng, TV kiểm tra bản mới trên GitHub. Nếu không có bản mới, ứng dụng bỏ qua lần kiểm tra tự động khi mở lại trong vòng sáu giờ. Để chủ động kiểm tra, mở **Nguồn → Cập nhật**. Khi có bản mới, chọn **Tải và cài đặt**, cho phép cài từ IPTV Studio nếu TV yêu cầu và xác nhận trong trình cài đặt của hệ thống. Nếu Fire OS không mở được trình cài đặt, dùng lệnh ADB ở trên.
- Ứng dụng kiểm tra dung lượng, SHA-256, tên gói, phiên bản và chứng chỉ của APK. Dùng bản cùng khóa ký để giữ dữ liệu. Nếu TV báo khác chữ ký, giữ bản đã cài cho tới khi có bản phù hợp.
- Khi Xtream bị ngắt trong lúc tải theo nhóm, dùng lại cùng nguồn và tài khoản để thử lại. Trong vòng 24 giờ, ứng dụng có thể dùng lại các nhóm đã tải xong nếu bộ nhớ đệm vẫn còn.

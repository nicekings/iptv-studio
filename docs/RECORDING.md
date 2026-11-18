# Ghi chương trình Live — IPTV Studio

## Ghi thủ công

1. Cài OBS Studio hoặc XSplit Broadcaster và hoàn tất thiết lập ban đầu của phần mềm đó.
2. Trong IPTV Studio, mở **Thiết lập quay**, chọn phần mềm và đường dẫn `.exe`.
3. Chọn một kênh Live, bấm **Ghi ▾ → Mở trong …**. Ứng dụng mở phần mềm quay và chuẩn bị nguồn kênh.
4. Bấm **Start Recording / Record** trong phần mềm quay. Chất lượng, định dạng, nơi lưu và thao tác dừng được quản lý ở đó.

Bấm “Mở trong …” không tự bắt đầu ghi. IPTV Studio tiếp tục cấp hình và tiếng khi thu nhỏ. Dừng bản ghi trước khi đổi kênh, dừng phát hoặc ngắt liên kết. Trong lúc đang ghi, nút đóng IPTV Studio thu nhỏ cửa sổ để duy trì nguồn.

Luồng IPTV được đọc một lần rồi chuyển qua RTSP cục bộ cho trình xem và phần mềm quay. URL/tài khoản của nhà cung cấp không được chép vào cảnh quay. Preview trong IPTV Studio được tắt tiếng khi liên kết để tránh âm thanh lặp. Muốn nghe, bật chế độ nghe kiểm tra nguồn trong phần mềm quay.

## Thiết lập một lần

### OBS Studio

- Dùng OBS 28 trở lên. Trong **Thiết lập quay**, chọn OBS và giữ **Tự thiết lập kết nối OBS**, rồi bấm **Thiết lập tự động và mở OBS**. Lần đầu đóng OBS trước; app thiết lập WebSocket, lưu kết nối và mở OBS. Nếu đã chọn kênh Live, hình/tiếng và cảnh được chuẩn bị ngay. Nếu chưa chọn kênh, chọn Live rồi bấm **Ghi → Mở trong OBS Studio**.
- Kết nối có sẵn được giữ nguyên. Khi cần tạo cấu hình mới, app dùng mật khẩu ngẫu nhiên, chọn cổng trống và sao lưu cấu hình cũ. Nếu OBS đang mở nhưng chưa bật WebSocket, đóng OBS rồi thử lại; app sẽ báo hướng dẫn thay vì tự ghi đè cấu hình đang dùng.
- Có thể bỏ chọn tự thiết lập để nhập thủ công: **Tools → WebSocket Server Settings → Enable WebSocket server**, giữ xác thực, sao chép cổng/mật khẩu vào IPTV Studio. Nếu chưa cài OBS, nút tải mở trang chính thức; chọn `obs64.exe` sau khi cài.
- IPTV Studio tạo/chọn **Profile: IPTV Studio**, **Scene Collection: IPTV Studio**, cảnh **IPTV Studio**, nguồn **IPTV Studio · Live**. Collection này tắt micro và Desktop Audio để chỉ thu tiếng kênh.
- Khi mở kênh, canvas và đầu ra được đặt đúng độ phân giải/fps mà kênh cung cấp, kể cả 59,94 fps; nguồn được căn đầy khung, giữ tỷ lệ và bật giải mã phần cứng. Relay chuyển tiếp video gốc, không nén lại.
- Profile mới mặc định ghi MKV chất lượng cao. Chọn encoder, nơi lưu và chất lượng trong **Settings → Output → Recording** của profile này. Các lần mở sau giữ lựa chọn ghi của bạn; độ phân giải/fps tiếp tục theo kênh.

### XSplit Broadcaster — cần thiết lập tiện ích

- Đăng nhập và hoàn tất thiết lập XSplit.
- Tạo đúng một cảnh **IPTV Studio**. Thêm **Video/Network Stream → RTSP**, sao chép địa chỉ nguồn trong **Thiết lập quay**. Khi mở kênh, tiện ích tự chọn UDP cục bộ và làm mới nguồn sau khi đã có hình. Chỉ thu âm thanh của stream, tắt micro/âm thanh hệ thống.
- Chọn độ phân giải/fps của kênh trên thanh đầu XSplit; app hiện thông báo nếu đang lệch nguồn. Phần này cần chỉnh trong XSplit. Thử Record một lần và hoàn tất các hộp thoại ban đầu trước khi hẹn giờ. Trên bản miễn phí đã thử, độ phân giải/fps cao hiện lựa chọn watermark; dùng cấu hình không cần hộp thoại nếu muốn ghi theo lịch.
- Trong **Extensions → Add extension → Add extension file**, thêm tệp tiện ích ở **Thiết lập quay**, cấp quyền điều khiển cho tiện ích. Mở tiện ích vừa thêm trong menu Extensions; trang phải hiển thị đã kết nối.
- Lưu presentation. Giữ tiện ích mở khi hẹn ghi. Việc tự khôi phục tiện ích sau khi đóng hoàn toàn XSplit chưa được xác nhận; chỉ hẹn ghi khi XSplit và tiện ích đang sẵn sàng.

Hãy ghi thử một chương trình ngắn và kiểm tra hình, tiếng, nơi lưu trước khi dùng lịch ghi tự động.

## Hẹn ghi từ EPG

1. Mở kênh Live, bấm **Hẹn ghi** trong phần EPG.
2. Chọn chương trình hoặc nhập giờ bắt đầu/kết thúc theo giờ máy; chọn phần mềm quay rồi lưu.
3. Xem trạng thái, hủy lịch hoặc dừng sớm tại **Lịch ghi**.

Giờ nhập tay phải nằm trong tương lai. Nếu chọn chương trình EPG đang phát, nút **Ghi phần còn lại** và lời nhắc cho biết lượt ghi bắt đầu ngay sau khi chuẩn bị. Danh sách lịch tự cập nhật, giữ dòng đang chọn; OBS có nút mở thư mục bản ghi đã lưu.

Windows Task Scheduler mở IPTV Studio trước giờ ghi tối đa 90 giây để chuẩn bị. Máy phải bật, đang thức và người dùng đã đăng nhập. Ứng dụng không đánh thức máy, không chạy ở màn hình đăng nhập và không bù lại nội dung đã phát khi máy tắt.

Ứng dụng có thể chuyển kênh trong thời gian chuẩn bị. Không nhận lịch trùng thời gian. Khi một phiên ghi/phát trực tiếp khác đang chạy trong phần mềm quay, lịch mới báo thất bại và giữ phiên hiện tại.

Lịch chỉ báo hoàn tất sau khi phần mềm quay xác nhận đã dừng. Nếu mất kết nối điều khiển lúc hết giờ, ứng dụng giữ lịch đang xử lý và tiếp tục thử kết nối để dừng; người dùng cũng có thể dừng trực tiếp. Phiên bị gián đoạn, bắt đầu trễ hoặc dừng sớm được đánh dấu **Ghi một phần**. Nếu IPTV Studio bị buộc tắt, lần mở lại đánh dấu phiên dang dở và yêu cầu kiểm tra bản ghi còn mở; không tự nhận quyền điều khiển một phiên ghi không xác định.

Đường dẫn tệp được lưu tự động cho OBS; với phần mềm chưa trả về đường dẫn, mở thư mục bản ghi trong phần mềm quay. Di chuyển bản ZIP sang thư mục khác cần mở IPTV Studio một lần để cập nhật đường dẫn tác vụ Windows.

## Dữ liệu và kết nối

Thiết lập nằm trong `recorders.dat`, được mã hóa DPAPI theo tài khoản Windows. Lịch nằm trong SQLite cùng thư viện hiện có. RTSP và tiện ích chỉ lắng nghe tại `127.0.0.1`. Gỡ cài đặt xóa các tác vụ Windows của thư mục dữ liệu mặc định, giữ dữ liệu thư viện.

MediaMTX 1.21.4 và XJS 2.14.1 được đóng gói kèm giấy phép. OBS và XSplit được cài riêng. FFmpeg chỉ dùng tạo/kiểm tra video thử, không được đóng gói trong ứng dụng.

Tài liệu kỹ thuật: [OBS WebSocket](https://github.com/obsproject/obs-websocket/blob/master/docs/generated/protocol.md), [XJS](https://xjsframework.github.io/), [MediaMTX](https://github.com/bluenviron/mediamtx/releases/tag/v1.21.4).

# IPTV Studio 0.5.0 — Windows x64

IPTV Studio miễn phí, không cần trial hoặc key. Mọi tính năng đều sử dụng được mà không phải ủng hộ. App không cung cấp kênh hay tài khoản IPTV; hãy thêm nguồn bạn có quyền sử dụng.

## Bắt đầu

Chạy bộ cài hoặc giải nén toàn bộ ZIP và mở **IPTV Studio.exe**. Bản tự chứa đã kèm .NET và trình phát; giữ các DLL, thư mục `libvlc`, `relay`, `updater` và `docs` đi cùng.

1. Bấm **Thêm nguồn** → chọn M3U hoặc Xtream.
2. Nhập URL/file playlist hoặc thông tin máy chủ và tài khoản. Có thể thêm XMLTV để xem EPG.
3. Bấm **Kết nối và lưu**, chọn Live TV, Phim hoặc Phim bộ.
4. Space phát/tạm dừng; F11 toàn màn hình; Esc thoát; M tắt âm; Ctrl+F tìm kiếm.

**Thiết lập quay** kết nối OBS Studio/XSplit. Mở kênh bằng **Ghi → Mở trong…**; thao tác ghi/dừng trong phần mềm quay. **Hẹn ghi** tạo lịch từ EPG hoặc giờ nhập tay. Máy cần bật, thức và đăng nhập Windows. Xem `docs/RECORDING.md`.

## Cộng đồng và cập nhật

- **Ủng hộ**: QR Techcombank được nhúng sẵn, xem được offline; sao chép tài khoản hoặc lưu ảnh QR. Việc ủng hộ hoàn toàn tự nguyện.
- **Cập nhật**: kiểm tra thủ công hoặc bật tự động. App tự kiểm tra khi mở và mỗi 6 giờ, tải bộ cài ở nền, kiểm tra chữ ký và SHA-256. Bản cài đặt sẽ cập nhật khi bạn thoát; có thể chọn cập nhật ngay sau khi dừng xem và kết thúc ghi. App không tự ngắt phiên đang chạy.
- Bản portable cần chọn **Chạy bộ cài cập nhật**; trình cài đặt cho phép kiểm tra thư mục và lựa chọn cài đặt.
- **Lịch sử phiên bản**: tìm phiên bản/tính năng và đọc changelog. Lịch sử đi kèm app hoạt động offline, bổ sung bản mới sau khi kiểm tra cập nhật thành công.
- **Giới thiệu**: phiên bản và thông tin thư viện. Nút **VI / EN** chuyển ngôn ngữ và lưu lựa chọn cho lần mở sau.

Trang phát hành: https://github.com/nicekings/iptv-studio/releases

## Dữ liệu

Nguồn, yêu thích, lịch sử, thiết lập và lịch ghi được giữ khi nâng cấp từ 0.4.0. Dữ liệu nằm tại `%LOCALAPPDATA%\IptvStudio`; thông tin nguồn được mã hóa DPAPI theo tài khoản Windows. App không liên hệ server license và không thu thập mã máy để dùng thử nữa.

Lỗi mạng khi kiểm tra bản mới không khóa sử dụng. Nếu tải bị hủy hoặc file không hợp lệ, app giữ bản hiện tại. Mở mục Cập nhật để thử lại. Giữ cấu hình của OBS/XSplit khi cập nhật IPTV Studio.

## English

IPTV Studio is free, with no trial or activation key. Add your own authorized M3U/Xtream sources. Use **VI / EN** to switch the interface language. Updates are downloaded from GitHub Releases and verified before installation. Installed builds update on exit; portable builds open the installer when requested. Active playback and recordings are not interrupted automatically. Your library and settings are retained during upgrades.

Third-party notices are in `docs/licenses`; source links and versions are listed in `docs/THIRD-PARTY.md`. These components retain their own licenses. The app and installer are not Authenticode-signed; the update feed uses a separate release signature.

# IPTV Studio — Changelog

## 0.5.1 · 2026-12-14

[Tải bộ cài / Download installer](https://github.com/nicekings/iptv-studio/releases/download/v0.5.1/IPTV-Studio-Setup.exe) · [ZIP portable](https://github.com/nicekings/iptv-studio/releases/download/v0.5.1/IPTV-Studio-0.5.1-win-x64.zip)

- Duyệt và lọc thư viện lớn nhanh hơn theo nguồn, nhóm và loại nội dung.
- Khi máy chủ Xtream chỉ trả một phần danh mục, ứng dụng giữ các mục đã lưu cho phần chưa tải được.
- Giữ danh sách tập, yêu thích và tiến độ xem khi nguồn phim bộ tạm thời gián đoạn.

Đã thử nâng cấp từ 0.5.0 và kiểm tra dữ liệu sau khi cài. Thông tin cập nhật có chữ ký ECDSA. Tệp EXE chưa được ký Authenticode.

### English

- Browse and filter large libraries faster by source, group and media type.
- Keep previously saved entries for any sections missing from a partial Xtream refresh.
- Preserve episodes, favorites and playback progress when the series catalog is temporarily unavailable.

Tested the upgrade from 0.5.0 with user data retained. The update manifest is signed with ECDSA. The Windows executables are not Authenticode-signed.

## 0.5.0 · 2026-11-18

- IPTV Studio miễn phí, không còn trial, nhập key hay giới hạn thời gian sử dụng.
- Thêm mục Ủng hộ với QR Techcombank, thông tin tài khoản và nút sao chép.
- Tự kiểm tra và tải bản cập nhật từ GitHub Releases; cài đặt khi đã kết thúc phiên xem/ghi.
- Xác minh chữ ký bản phát hành và SHA-256 của bộ cài trước khi cập nhật.
- Thêm lịch sử phiên bản, trang giới thiệu và giao diện tiếng Việt / English.
- Giữ nguồn IPTV, yêu thích, lịch sử và lịch ghi hiện có khi nâng cấp.

### English

- IPTV Studio is free, with no trial, activation key or usage time limit.
- Added Support with a Techcombank QR code, bank details and copy actions.
- Automatically checks and downloads updates from GitHub Releases; installs after viewing and recording end.
- Verifies release signatures and installer SHA-256 checksums before updating.
- Added release history, About and Vietnamese / English interface languages.
- Preserves existing IPTV sources, favorites, history and recording schedules when upgrading.

## 0.4.0 · 2026-11-17

- Bản phát hành trước có trial và kích hoạt bằng key. Cơ chế này đã được bỏ từ 0.5.0.
- Bổ sung kiểm soát phiên ghi do app khởi tạo và xử lý lệnh ghi chưa được xác nhận.

### English

- This earlier release used trials and license keys. Licensing was removed in 0.5.0.
- Added ownership tracking for app-started recordings and reconciliation of unconfirmed recording commands.

## 0.3.2 · 2026-11-16

- Cải thiện tải nguồn lớn và tiếp tục tải các nhóm Xtream sau gián đoạn.
- Bộ cài ghi nhớ thư mục cài đặt và lựa chọn lối tắt.

### English

- Improved large-source imports and resuming Xtream groups after interruptions.
- The installer remembers the installation folder and shortcut preferences.

## 0.3.0 · 2026-11-16

- Mở kênh trong OBS Studio / XSplit Broadcaster và hẹn ghi từ EPG.
- Tự chuẩn bị kênh và ghi theo lịch qua Windows Task Scheduler.

### English

- Open channels in OBS Studio / XSplit Broadcaster and schedule recordings from the EPG.
- Automatically prepare scheduled channels using Windows Task Scheduler.

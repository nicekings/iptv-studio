# Third-party components

Bundled components retain their original licenses. The `licenses` directory includes the license and notice files supplied with the corresponding packages. `package-inventory.json` records managed dependency versions. Runtime notices are copied from the exact .NET runtime packs used for publishing.

- VLC/libVLC 3.0.24: VideoLAN. Source and license materials: https://download.videolan.org/pub/videolan/vlc/3.0.24/ and https://code.videolan.org/videolan/vlc
- LibVLCSharp 3.10.2: https://code.videolan.org/videolan/LibVLCSharp
- MediaMTX 1.21.4: https://github.com/bluenviron/mediamtx/tree/v1.21.4 (MIT). The relay folder contains its LICENSE.
- .NET / WPF: https://github.com/dotnet/runtime and https://github.com/dotnet/wpf. Exact runtime version appears in `IPTV Studio.runtimeconfig.json`.
- Microsoft.Data.Sqlite / SQLite: https://github.com/dotnet/efcore and https://sqlite.org/src/
- XSplit JavaScript framework: the XSplit bridge folder contains the upstream license. OBS Studio and XSplit Broadcaster are separate applications and are not bundled.
- NSIS 3.13: https://nsis.sourceforge.io/Download . Installer distribution includes its COPYING notice.

The QR asset is generated locally from the owner's public bank details. Python qrcode/Pillow and ZXing are build/verification tools and are not included in the application.

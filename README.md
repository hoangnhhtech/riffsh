# Riffsh — bản dùng thử / trial builds

Riffsh là một ứng dụng terminal: các shell chạy trong một tiến trình riêng, nên
đóng (hay cửa sổ bị treo, crash) cũng không làm mất terminal. Mở lại là về đúng
chỗ cũ.

*Riffsh is a terminal app whose shells live in a separate session host, so
closing or crashing the window never kills a shell. Reopen it and you are back
where you were.*

Repo này chỉ chứa **bộ cài** để dùng thử. Tải ở mục
[Releases](../../releases/latest).

## Tải bản nào / Which file

| Máy | Tệp |
|---|---|
| macOS, chip Apple (M1 trở lên) | `Riffsh_<version>_aarch64.dmg` |
| Windows 10/11, máy Intel/AMD (phổ biến nhất) | `Riffsh_<version>_x64-setup.exe` |
| Windows 11 trên ARM (Surface Pro X, Snapdragon…) | `Riffsh_<version>_arm64-setup.exe` |
| Linux x86-64 (Ubuntu 22.04 trở lên, Debian 12…) | `.deb`, hoặc `.AppImage` cho mọi bản phân phối |

`SHA256SUMS` để kiểm tra tệp tải về không bị hỏng:
`shasum -a 256 -c SHA256SUMS` (macOS/Linux), `Get-FileHash <tệp>` (Windows).

## Cảnh báo khi mở lần đầu / First-run warnings

Bản dùng thử **chưa được ký số** (chưa mua chứng chỉ của Apple/Microsoft), nên hệ
điều hành sẽ cảnh báo. Đây là điều bình thường với bản chưa ký.

*These trial builds are **not code-signed**, so your OS will warn the first time.*

- **Windows** — "Windows protected your PC": bấm **More info → Run anyway**.
- **macOS** — "Apple could not verify Riffsh…": kéo Riffsh vào *Applications*,
  mở một lần, rồi vào **System Settings → Privacy & Security → Open Anyway**.
  Hoặc chạy trong Terminal: `xattr -dr com.apple.quarantine /Applications/Riffsh.app`
- **Linux** — `.deb`: `sudo apt install ./Riffsh_<version>_amd64.deb`.
  `.AppImage`: `chmod +x Riffsh_*.AppImage && ./Riffsh_*.AppImage`.

## Giới hạn của bản dùng thử / Known limits

- **Không cần tài khoản.** Mọi tính năng terminal chạy được ngay, không cần mạng.
  Nút *Đăng nhập* chưa dùng được ở bản này (chưa có máy chủ công khai).
- **Báo bản mới:** Riffsh hỏi trang Releases của repo này lúc mở và mỗi 6 giờ; có
  bản mới thì hiện một chấm trên thanh công cụ và một dòng trong *About*, kèm nút mở
  trang tải. Riffsh không tự tải hay cài gì. GitHub chỉ thấy địa chỉ IP và số phiên
  bản đang chạy.
- Bản Linux mới được kiểm trong container, chưa được mở trên một máy Linux có màn
  hình thật. Nếu cửa sổ không mở, hãy báo lại.
- Không gửi dữ liệu sử dụng (telemetry) đi đâu cả.

## Góp ý / Feedback

Mở một [Issue](../../issues) kèm: hệ điều hành và phiên bản, tệp đã cài, chuyện
gì xảy ra. Nhật ký của ứng dụng (đính kèm nếu được): `~/Library/Logs/Riffsh/riffsh.log`
(macOS), `%LOCALAPPDATA%\riffsh\riffsh.log` (Windows),
`$XDG_RUNTIME_DIR/riffsh/riffsh.log` (Linux).

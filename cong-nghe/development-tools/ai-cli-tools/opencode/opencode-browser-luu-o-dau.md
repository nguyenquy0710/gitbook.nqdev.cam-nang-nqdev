---
description: >-
  OpenCode Browser lưu profile Chromium ở đâu trên Windows, macOS, Linux? Cách
  nhận diện qua User Agent và xác nhận Profile Path bằng chrome://version.
---

# OpenCode Browser lưu ở đâu

Nhiều người tưởng OpenCode Browser chạy ngay trên server nơi agent làm việc, nhưng thực tế **browser chạy trên máy cài OpenCode Desktop app** — server chỉ điều khiển nó từ xa qua RPC. Bài này chỉ ra cách nhận diện vị trí đó qua User Agent, các đường dẫn profile thường gặp và cách xác nhận chính xác trên từng hệ điều hành.

## Phát hiện quan trọng: đọc User Agent

User Agent quan sát được của browser:

{% code title="User Agent" overflow="wrap" lineNumbers="true" %}
```text
Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/152.0.7977.167
```
{% endcode %}

* **Platform `Win32`, `Windows NT 10.0; Win64; x64`:** browser đang chạy trên **Windows**.
* **Chrome/152:** nhân browser là Chromium (embedded trong OpenCode Desktop app), không phải trình duyệt bên ngoài.

👉 Kết luận: **OpenCode Browser nằm trên máy Windows chạy Desktop app**, còn server (nơi agent chạy, ví dụ Linux) chỉ gửi lệnh điều khiển (mở trang, click, lấy nội dung…) qua RPC. Muốn tìm cookies/session của browser, phải tìm trên máy Windows đó — không tìm trên server.

## Profile thường lưu ở đâu

OpenCode Desktop app dùng Chromium embedded, nên profile (cookies, `localStorage`, `sessionStorage`, lịch sử…) thường nằm trong thư mục dữ liệu ứng dụng của từng hệ điều hành. Các đường dẫn dưới đây là **ước tính/thường gặp**, chưa chắc đúng tuyệt đối với mọi bản build — hãy xác nhận lại bằng cách ở mục dưới.

| Hệ điều hành | Đường dẫn profile (ước/thường gặp) |
| -------------- | ------------------------------------ |
| Windows | `%APPDATA%\OpenCode\` hoặc `%LOCALAPPDATA%\OpenCode\` (Chromium profile nằm trong đó) |
| macOS | `~/Library/Application Support/OpenCode/` |
| Linux | `~/.config/OpenCode/` hoặc `~/.local/share/opencode/` |

### Bên trong profile có gì?

Chromium thường dùng layout chuẩn, nên trong thư mục OpenCode thường có một trong hai cấu trúc:

* **Layout chuẩn Chromium:** `.../OpenCode/User Data/Default/` — nơi chứa `Cookies` (SQLite), `localStorage`, `sessionStorage`.
* **Layout tuỳ biến:** `.../OpenCode/browser-profile/` — nếu bản build dùng profile riêng thay vì layout chuẩn.

## Cách xác nhận chính xác

Đừng đoán đường dẫn — xác nhận trực tiếp trên máy chạy Desktop app bằng một trong ba cách sau. Cách `chrome://version` cho kết quả chắc chắn nhất.

### Cách 1: Mở `chrome://version` trong browser

1. Mở OpenCode Browser.
2. Truy cập `chrome://version`.
3. Đọc dòng **Profile Path** — đó là thư mục profile chính xác của phiên browser này.

{% hint style="info" %}
`Profile Path` là bằng chứng cuối cùng: mọi suy đoán về `%APPDATA%`, `User Data/Default` hay `browser-profile/` đều phải khớp với giá trị này.
{% endhint %}

### Cách 2: Kiểm tra bằng File Explorer (Windows)

1. Mở File Explorer, gõ `%APPDATA%` vào thanh địa chỉ.
2. Tìm thư mục `OpenCode`.
3. Mở sâu vào trong và kiểm tra xem có `Default/Cookies` (file SQLite) không — có thì đó là Chromium profile.

### Cách 3: Xem trong Settings của Desktop app

Trong OpenCode Desktop app, vào **Settings** và tìm mục hiển thị đường dẫn data/profile. Nếu app tự chỉ ra thư mục dữ liệu, đối chiếu với `Profile Path` ở Cách 1.

## Lưu ý quan trọng

{% hint style="warning" %}
Profile Chromium chứa **cookies đăng nhập, token trong `localStorage`/`sessionStorage`** — tương đương phiên đăng nhập của bạn. Không chia sẻ, không commit thư mục profile này lên Git, và chỉ xoá/sao chép khi đã đóng hẳn Desktop app để tránh hỏng SQLite `Cookies`.
{% endhint %}

* **Server không chứa profile:** nếu agent chạy trên Linux server, đừng tìm `~/.config/OpenCode/` trên server với mục đích tìm cookies của Desktop browser — dữ liệu đó nằm ở máy client.
* **Đường dẫn chỉ là tham khảo:** tên thư mục (`User Data/Default` hay `browser-profile/`) có thể thay đổi theo bản build; `chrome://version` → **Profile Path** luôn đáng tin hơn mọi tài liệu.

## Kết luận

**User Agent `Windows NT 10.0; Win64; x64` + platform `Win32`** cho thấy OpenCode Browser chạy trên máy Windows cài Desktop app, được server điều khiển qua RPC. Profile thường nằm ở `%APPDATA%\OpenCode\` / `%LOCALAPPDATA%\OpenCode\` (trong `User Data/Default/` hoặc `browser-profile/`), và cách xác nhận chính xác nhất là mở `chrome://version` để đọc **Profile Path**.

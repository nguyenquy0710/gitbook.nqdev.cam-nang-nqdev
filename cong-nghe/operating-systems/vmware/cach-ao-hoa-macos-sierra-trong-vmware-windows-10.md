---
description: >-
  Hướng dẫn ảo hóa macOS Sierra trên VMware chạy Windows 10: dùng Unlocker để vá
  VMware, tạo máy ảo và cấu hình ban đầu.
---

# Cách ảo hóa macOS Sierra trong VMWare Windows 10

Ảo hóa hệ điều hành là một thứ ngày càng phổ biến trong giới hâm mộ công nghệ, vì nó cho phép chúng ta có hai hệ điều hành trên cùng một máy tính. Một ví dụ về điều này là ảo hóa Mac OS X El Capitan bằng VirtualBox hoặc trường hợp ngược lại, đó là ảo hóa Windows 10 trên Mac.

Với sự xuất hiện của hệ điều hành mới của Apple có tên macOS Sierra cách đây không lâu, nhiều người dùng rất muốn dùng thử các tính năng và phạm vi mới của hệ thống mới và tuyệt vời này, nhưng họ không luôn có nguồn tài chính để mua máy tính Mac với giá cao. Do đó, giải pháp thiết thực nhất là triển khai **ảo hóa Mac OS Sierra trong môi trường Windows 10**.

Chúng tôi biết sự không tương thích về nhiều mặt giữa các hệ điều hành Windows và Mac OS nhưng trong phân tích này, chúng tôi sẽ xem cách chúng tôi có thể gắn máy ảo Mac OS Sierra trong môi trường VMware trong Windows 10.

{% hint style="info" %}
Tải VMware Workstation từ trang chủ VMware/Broadcom. Công cụ **Unlocker** (ví dụ `unlocker208.zip`) dùng để vá VMware cho phép tạo máy ảo macOS — tải từ repository `paolo-projects/unlocker` trên GitHub.
{% endhint %}

### 1. Tạo máy ảo trong VMware Windows 10

**Bước 1.** Dùng công cụ vá để kích hoạt hỗ trợ VMware cho máy macOS Sierra. Mở thư mục đã giải nén của Unlocker:

```
Tất cả Công cụ / Công cụ vá / công cụ mở khóa208
```

Nhấp chuột phải vào tệp **win-install.cmd** và chọn **Run as administrator**.

Khi chọn tùy chọn này, cửa sổ dòng lệnh sẽ mở ra và quá trình vá diễn ra tự động.

{% hint style="warning" %}
Phải **tắt hẳn VMware** (kể cả các service nền) trước khi chạy Unlocker, nếu không quá trình vá sẽ thất bại. Sau khi vá xong, khởi động lại VMware để nhận diện các tuỳ chọn macOS.
{% endhint %}

**Bước 2.** Sau khi quá trình vá hoàn tất, mở VMware và tạo máy ảo mới. Trong hộp thoại **New Virtual Machine Wizard**, chọn **Typical** → trỏ tới file cài đặt macOS (`.iso` hoặc `.cdr`) → ở bước **Guest Operating System** chọn **Apple Mac OS X** với phiên bản **macOS 10.12** (Sierra).

### 2. Cấu hình sau khi tạo máy ảo

Trước khi khởi động lần đầu, mở **Settings** của máy ảo và điều chỉnh:

* **Memory:** tối thiểu 4 GB (khuyến nghị 8 GB nếu host đủ RAM).
* **Processors:** 2 core trở lên.
* **Hard Disk:** 40 GB trở lên, định dạng SCSI.
* **Display:** bật tăng tốc đồ hoạ 3D nếu card đồ hoạ hỗ trợ.
* **USB Controller:** chọn **USB 2.0** hoặc **3.0** để nhận thiết bị ngoài.

### 3. Xử lý sự cố thường gặp

| Hiện tượng | Nguyên nhân | Cách xử lý |
|---|---|---|
| Không thấy tuỳ chọn Apple Mac OS X | Unlocker chưa chạy hoặc chạy khi VMware còn bật | Tắt hết service VMware, chạy lại `win-install.cmd` bằng quyền admin |
| Máy ảo báo lỗi "CPU has been disabled by the guest operating system" | Thiếu cờ ảo hoá hoặc chưa vá đúng | Bật VT-x/AMD-V trong BIOS, kiểm tra lại bản Unlocker |
| Boot vào màn hình táo nhưng treo | Thiếu `smc.version = "0"` trong file `.vmx` | Thêm dòng `smc.version = "0"` vào file `.vmx` khi máy ảo đã tắt |
| Màn hình đen sau khi cài | Thiếu VMware Tools / driver đồ hoạ | Cài VMware Tools bản tương thích, giảm độ phân giải khi cài |

{% hint style="warning" %}
Việc ảo hoá macOS trên phần cứng không phải Apple có thể vi phạm **Điều khoản dịch vụ (EULA)** của Apple. Nội dung này chỉ nhằm mục đích học tập và nghiên cứu kỹ thuật; hãy cân nhắc trước khi dùng cho mục đích khác.
{% endhint %}

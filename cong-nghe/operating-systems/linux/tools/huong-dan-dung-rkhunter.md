---
description: >-
  Hướng dẫn cài đặt và sử dụng rkhunter để phát hiện rootkit, malware trên Linux:
  baseline, quét, xử lý cảnh báo và tự động hóa.
---

# Hướng dẫn dùng rkhunter

`rkhunter` (Rootkit Hunter) là công cụ dòng lệnh quét hệ thống Linux để phát hiện **rootkit, backdoor, exploit và malware đã biết**. Nó kiểm tra các file hệ thống (binary, thư mục ẩn, module kernel, cổng mạng, tiến trình đáng ngờ…) dựa trên **cơ sở dữ liệu chữ ký (signature)** và so sánh với **baseline thuộc tính file** bạn đã tạo khi máy còn sạch.

Bài viết này thuộc chuỗi kiến thức thực chiến của **Cẩm nang NQDEV**. Thay vì liệt kê toàn bộ man page, chúng ta đi từ cài đặt, chuẩn bị baseline, quét, xử lý cảnh báo đến tự động hóa.

***

## 1. rkhunter là gì?

* **Rootkit Hunter:** quét file hệ thống để tìm dấu vết rootkit/malware đã được biết đến.
* **Signature-based:** dựa trên dữ liệu chữ ký được cập nhật qua `rkhunter --update`.
* **File property baseline:** ghi lại thuộc tính (hash, quyền, kích thước…) của file hệ thống qua `rkhunter --propupd`, để phát hiện file bị thay đổi sau này.
* **Log tập trung:** mọi kết quả được ghi vào `/var/log/rkhunter.log`.

> 💡 `rkhunter` không "chữa" nhiễm trùng — nó chỉ **phát hiện và báo cáo**. Quyết định xử lý vẫn là của bạn.

***

## 2. Cài đặt

Chọn tab phù hợp với distro của bạn:

{% tabs %}
{% tab title="Debian / Ubuntu" %}
```bash
sudo apt update
sudo apt install -y rkhunter
```
{% endtab %}
{% tab title="RHEL / Rocky / Alma (cần EPEL)" %}
```bash
sudo dnf install -y epel-release
sudo dnf install -y rkhunter
```
Trên CentOS 7 dùng `yum` thay cho `dnf`:
```bash
sudo yum install -y epel-release
sudo yum install -y rkhunter
```
{% endtab %}
{% endtabs %}

Kiểm tra version sau khi cài:

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
rkhunter --version
```
{% endcode %}

***

## 3. Chuẩn bị lần đầu (máy còn sạch)

Chỉ thực hiện trên **máy còn sạch**, chưa nghi nhiễm. Nếu chạy trên máy đã bị xâm nhập, baseline sẽ ghi nhận trạng thái "đã nhiễm" và rkhunter không còn phát hiện được thay đổi.

### 3.1. Cập nhật dữ liệu chữ ký

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
sudo rkhunter --update
```
{% endcode %}

Lệnh này tải về dữ liệu chữ ký rootkit/malware mới nhất từ mirror.

### 3.2. Tạo baseline thuộc tính file

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
sudo rkhunter --propupd
```
{% endcode %}

`--propupd` (property update) ghi lại hash, quyền, kích thước… của các file hệ thống quan trọng vào database của rkhunter. Đây là **baseline** để so sánh trong các lần quét sau.

{% hint style="danger" %}
**Quan trọng:** không chạy `rkhunter --propupd` trên máy đã nghi nhiễm. Lệnh này sẽ "đóng dấu" trạng thái hiện tại làm baseline, khiến rkhunter bỏ qua các thay đổi do malware gây ra. Chỉ chạy khi chắc chắn máy sạch (vừa cài OS, hoặc sau khi đã kiểm tra và dọn dẹp xong).
{% endhint %}

***

## 4. Chạy quét

### 4.1. Quét toàn hệ thống

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
sudo rkhunter --check --skip-keypress
```
{% endcode %}

* `--check`: chạy toàn bộ kiểm tra.
* `--skip-keypress`: không dừng chờ phím Enter giữa các phần (phù hợp chạy non-interactive / cron).

### 4.2. Chỉ hiển thị cảnh báo

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
sudo rkhunter --check --skip-keypress --report-warnings-only
```
{% endcode %}

Chỉ in ra các mục `Warning` / `Suspicious`, bỏ qua phần `OK` — hữu ích khi quét trên server và chỉ muốn xem vấn đề.

### 4.3. Đọc kết quả và log

Kết quả mỗi mục thường là một trong ba trạng thái:

* **OK / Not found:** không phát hiện dấu hiệu đáng ngờ.
* **Warning / Suspicious:** có điều cần kiểm tra thêm.
* **Skipped:** mục bị bỏ qua (do cấu hình hoặc thiếu công cụ).

Toàn bộ output được ghi vào `/var/log/rkhunter.log`. Để lọc nhanh các cảnh báo:

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
sudo grep -i warning /var/log/rkhunter.log
```
{% endcode %}

***

## 5. Xử lý cảnh báo (Warning)

Một `Warning` **không đồng nghĩa** máy đã bị xâm nhập. rkhunter rất hay báo nhầm (false positive) với thay đổi hợp lệ (cập nhật gói, cấu hình tùy chỉnh, thư mục ẩn của ứng dụng…). Quy trình xử lý:

1. **Đọc log chi tiết** để biết chính xác mục nào bị cảnh báo và file/đường dẫn liên quan.
2. **Kiểm tra thủ công:** xem file có thuộc gói hệ thống hợp lệ không, hash có khớp với gói gốc không, tiến trình/cổng có giải thích được không.
3. Nếu xác định là **báo nhầm**, thêm whitelist vào `/etc/rkhunter.conf.local` (không sửa trực tiếp `/etc/rkhunter.conf` — file này sẽ bị ghi đè khi cập nhật gói).
4. Nếu xác định là **thật sự đáng ngờ**, xem mục 8 (Lưu ý).

Ví dụ các directive whitelist thường dùng trong `/etc/rkhunter.conf.local`:

{% code title="/etc/rkhunter.conf.local" overflow="wrap" lineNumbers="true" %}
```text
# Cho phép thư mục ẩn (ví dụ /dev/shm/.xxx của ứng dụng)
ALLOWHIDDENDIR=/dev/shm/.xxx

# Cho phép file ẩn
ALLOWHIDDENFILE=/etc/.pwd.lock

# Whitelist script đáng ngờ (ví dụ script khởi động hợp lệ)
SCRIPTWHITELIST=/usr/bin/needrestart
```
{% endcode %}

Sau khi cập nhật gói hệ thống hợp lệ (ví dụ `apt upgrade`), hash của binary hệ thống sẽ thay đổi và rkhunter sẽ cảnh báo. Cập nhật baseline:

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
sudo rkhunter --propupd
```
{% endcode %}

> ⚠️ Chỉ chạy `--propupd` sau khi đã xác nhận thay đổi là hợp lệ (do cập nhật gói chính thức), không phải để "tắt" cảnh báo đáng ngờ.

***

## 6. Cấu hình hay dùng (`/etc/rkhunter.conf.local`)

Tạo/sửa file `/etc/rkhunter.conf.local` để ghi đè cấu hình mà không bị mất khi cập nhật gói. Các tùy chọn thường dùng:

| Tùy chọn | Ý nghĩa |
| --- | --- |
| `MAIL-ON-WARNING=Yes` | Gửi email khi có cảnh báo |
| `MAIL_CMD=mail -s "[rkhunter] Warning" admin@example.com` | Lệnh gửi mail |
| `ALLOW_SSH_ROOT_USER=no` | Cảnh báo nếu SSH cho phép root login (khuyến nghị `no`) |
| `UPDATE_MIRRORS=1` | Tự động cập nhật danh sách mirror |
| `MIRRORS_MODE=0` | Chế độ mirror (0 = tự động chọn) |
| `WEB_CMD=curl` | Công cụ dùng để tải dữ liệu (curl/wget) |

Kiểm tra cú pháp cấu hình sau khi sửa:

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
sudo rkhunter --config-check
```
{% endcode %}

***

## 7. Chạy tự động

### 7.1. Trên Debian/Ubuntu (cron có sẵn)

Gói `rkhunter` trên Debian/Ubuntu thường cài sẵn cron. Bật/tắt trong `/etc/default/rkhunter`:

{% code title="/etc/default/rkhunter" overflow="wrap" lineNumbers="true" %}
```text
CRON_DAILY_RUN="yes"
CRON_DB_UPDATE="yes"
APT_AUTOGEN="yes"
```
{% endcode %}

* `CRON_DAILY_RUN`: chạy quét hằng ngày.
* `CRON_DB_UPDATE`: tự cập nhật database chữ ký.
* `APT_AUTOGEN`: tự chạy `--propupd` sau khi `apt` cài/cập nhật gói (tiện lợi, nhưng hãy chắc bạn tin tưởng các gói đã cài).

### 7.2. Tự đặt lịch (ví dụ hằng tuần)

Tạo file `/etc/cron.d/rkhunter-weekly`:

{% code title="/etc/cron.d/rkhunter-weekly" overflow="wrap" lineNumbers="true" %}
```text
# Chạy rkhunter mỗi Chủ nhật 03:00, chỉ báo cáo cảnh báo
0 3 * * 0 root /usr/bin/rkhunter --check --skip-keypress --report-warnings-only >> /var/log/rkhunter-weekly.log 2>&1
```
{% endcode %}

### 7.3. Tùy chọn: thông báo Discord khi có cảnh báo

Nếu bạn không muốn nhận email/thư mà muốn đẩy cảnh báo vào kênh Discord, có thể dùng một script nhỏ: **chỉ gửi khi rkhunter có cảnh báo hoặc bị lỗi, im lặng nếu máy sạch** (để không spam kênh). Báo cáo được đính kèm dưới dạng file `rkhunter.txt` nên không bị giới hạn 2000 ký tự của tin nhắn Discord.

#### Bước 1 — Lưu webhook URL an toàn

Webhook URL là bí mật — ai có nó cũng đăng được vào kênh. Không dán URL vào chat hay vào lệnh lưu history. Dùng `read -s` để nhập mà không hiện ra màn hình:

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
read -rsp 'Discord webhook URL: ' U; echo
printf "DISCORD_WEBHOOK_URL='%s'\n" "$U" | sudo install -m 600 -o root /dev/stdin /etc/rkhunter-discord.env
unset U
```
{% endcode %}

#### Bước 2 — Tạo script

{% code title="/usr/local/sbin/rkhunter-discord.sh" overflow="wrap" lineNumbers="true" %}
```bash
sudo tee /usr/local/sbin/rkhunter-discord.sh >/dev/null <<'EOF'
#!/bin/bash
set -u
. /etc/rkhunter-discord.env
: "${DISCORD_WEBHOOK_URL:?thiếu DISCORD_WEBHOOK_URL}"

HOST=$(hostname)
OUT=$(mktemp)
trap 'rm -f "$OUT"' EXIT

send() {  # $1 = nội dung, $2 = file đính kèm (tuỳ chọn)
  if [ -n "${2:-}" ]; then
    curl -sS --max-time 20 -o /dev/null \
      --form-string "content=$1" -F "files[0]=@$2;filename=rkhunter.txt" \
      "$DISCORD_WEBHOOK_URL"
  else
    curl -sS --max-time 20 -o /dev/null --form-string "content=$1" "$DISCORD_WEBHOOK_URL"
  fi
}

if [ "${1:-}" = "--test" ]; then
  send "✅ Test rkhunter webhook từ $HOST"
  exit 0
fi

/usr/bin/rkhunter --check --skip-keypress --report-warnings-only >"$OUT" 2>&1
rc=$?

case $rc in
  0) exit 0 ;;   # máy sạch → im lặng
  1) send "⚠️ rkhunter có cảnh báo trên $HOST ($(date '+%F %T'))" "$OUT" ;;
  *) send "❌ rkhunter lỗi (exit $rc) trên $HOST" "$OUT" ;;
esac
EOF
sudo chmod 750 /usr/local/sbin/rkhunter-discord.sh
```
{% endcode %}

#### Bước 3 — Đặt lịch 3 giờ sáng

Kiểm tra múi giờ trước (cron chạy theo giờ hệ thống):

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
timedatectl | grep 'Time zone'
```
{% endcode %}

Nếu máy đang để `Asia/Ho_Chi_Minh` (hoặc `Asia/Saigon`):

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
echo '0 3 * * * root /usr/local/sbin/rkhunter-discord.sh' | sudo tee /etc/cron.d/rkhunter-discord
```
{% endcode %}

Nếu máy đang để `UTC`, 3 giờ sáng giờ Việt Nam tương ứng `20:00` UTC ngày hôm trước (`0 20 * * *`), hoặc đổi múi giờ máy:

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
sudo timedatectl set-timezone Asia/Ho_Chi_Minh
```
{% endcode %}

#### Bước 4 — Tắt lịch cũ, bật phần phụ trợ

Để rkhunter không quét hai lần, đặt `CRON_DAILY_RUN` trống và bật hai tùy chọn còn lại:

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
sudo sed -i 's/^CRON_DAILY_RUN=.*/CRON_DAILY_RUN=""/;
             s/^CRON_DB_UPDATE=.*/CRON_DB_UPDATE="true"/;
             s/^APT_AUTOGEN=.*/APT_AUTOGEN="true"/' /etc/default/rkhunter
```
{% endcode %}

> ⚠️ `APT_AUTOGEN="true"` tự cập nhật baseline sau mỗi lần `apt` nâng cấp — chỉ bật sau khi máy đã sạch và bạn đã chạy `rkhunter --propupd`. Nếu bật sớm, baseline sẽ ghi nhận trạng thái xấu.

#### Bước 5 — Kiểm tra

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
sudo /usr/local/sbin/rkhunter-discord.sh --test    # phải có tin nhắn trên Discord
sudo /usr/local/sbin/rkhunter-discord.sh           # quét thật, im lặng nếu sạch
```
{% endcode %}

Nếu lệnh test không đến kênh Discord, chạy `sudo bash -x /usr/local/sbin/rkhunter-discord.sh --test` để xem `curl` báo lỗi gì (thường là sai URL hoặc máy không ra được internet).

> 💡 Nếu muốn nhận cả tin "quét xong, không có gì" mỗi ngày để biết cron vẫn chạy, sửa `case 0) exit 0 ;;` thành `case 0) send "✅ rkhunter sạch trên $HOST ($(date '+%F %T'))"; exit 0 ;;`.

***

## 8. Lưu ý

* **Báo nhầm phổ biến:** thư mục ẩn trong `/dev/shm`, SSH root login, script khởi động đáng ngờ. Kiểm tra từng cái, đừng whitelist bừa — mỗi whitelist là một "lỗ hổng" bạn tự tạo.
* **Nếu thật sự đáng ngờ:** đừng tin kết quả quét chạy trên chính máy đó (malware có thể giả mạo output). Boot từ **Live USB** hoặc gắn ổ đĩa vào máy khác để quét.
* **Dùng song song với AIDE** (Advanced Intrusion Detection Environment) — AIDE giám sát thay đổi file ở mức filesystem, bổ sung cho rkhunter (signature rootkit).
* Nếu biết rõ distro, có thể chỉnh lệnh cài đặt và đường dẫn file config cho phù hợp (ví dụ CentOS dùng `yum`/`/etc/sysconfig/rkhunter`).

***

## 🧭 Kết luận

Thứ tự đúng khi dùng rkhunter:

> 1. **Cài đặt** rkhunter + EPEL (nếu RHEL family).
> 2. **`rkhunter --update`** để lấy chữ ký mới.
> 3. **`rkhunter --propupd`** trên máy sạch để tạo baseline.
> 4. **`rkhunter --check --skip-keypress`** để quét.
> 5. Đọc log, xử lý Warning, whitelist có kiểm soát trong `/etc/rkhunter.conf.local`.
> 6. Bật cron / `APT_AUTOGEN` để tự động hóa.

Ba điều cần nhớ:

1. **Không chạy `--propupd` trên máy đã nghi nhiễm** — đó là cách tự "xóa bằng chứng".
2. **Mỗi whitelist phải có lý do** — đừng tắt cảnh báo chỉ để cho sạch log.
3. **Khi đáng ngờ thật, quét từ Live USB/máy khác** — không tin chính máy bị nhiễm.

> 💬 Bạn đang hardening server Linux và muốn phát hiện rootkit sớm? Cài rkhunter, chạy `sudo rkhunter --update && sudo rkhunter --propupd` trên máy sạch, sau đó `sudo rkhunter --check --skip-keypress --report-warnings-only`. Nếu có Warning, đọc `/var/log/rkhunter.log` và xử lý từng cái một.

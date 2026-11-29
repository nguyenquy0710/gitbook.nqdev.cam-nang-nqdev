---
description: >-
  Debian: bản phân phối Linux mã nguồn mở, ổn định, được cộng đồng bảo trì và
  cập nhật liên tục — cách cài đặt, quản lý gói và vận hành cơ bản.
---

# Debian

**Debian** là một trong những bản phân phối Linux lâu đời và ổn định nhất, được duy trì bởi cộng đồng tình nguyện viên trên toàn thế giới. Debian là nền tảng của rất nhiều hệ điều hành khác — trong đó có Ubuntu — nên kiến thức về Debian dùng lại được gần như nguyên vẹn khi làm việc với các hệ thống phái sinh.

## Vì sao chọn Debian

* **Ổn định cao**: gói phần mềm được kiểm thử kỹ trước khi vào bản phát hành chính thức, phù hợp cho server chạy dài hạn.
* **Chu kỳ hỗ trợ dài**: mỗi bản stable được hỗ trợ khoảng 5 năm, có LTS.
* **Kho gói khổng lồ**: hơn 60.000 gói phần mềm, gần như nhu cầu nào cũng có sẵn.
* **Không phụ thuộc nhà cung cấp**: hoàn toàn do cộng đồng điều hành, không có bản "thương mại" khoá tính năng.

## Các nhánh phát hành

| Nhánh | Đặc điểm | Phù hợp |
|---|---|---|
| `stable` | Đã kiểm thử kỹ, ít thay đổi | Server production |
| `testing` | Gói mới hơn, đang được kiểm thử | Máy dev, muốn phần mềm mới |
| `unstable` (sid) | Mới nhất, có thể lỗi | Chỉ cho người phát triển gói |
| `oldstable` | Bản trước, vẫn còn hỗ trợ | Hệ thống chưa kịp nâng cấp |

## Quản lý gói với APT

Debian dùng `dpkg` ở lớp thấp và `apt` ở lớp cao. Trong thực tế gần như chỉ cần `apt`.

{% code title="Bash" overflow="wrap" lineNumbers="true" %}
```bash
# Cập nhật danh sách gói và nâng cấp hệ thống
sudo apt update
sudo apt upgrade -y

# Nâng cấp có xử lý thay đổi phụ thuộc (dùng khi nâng phiên bản lớn)
sudo apt full-upgrade -y

# Tìm và xem thông tin gói
apt search nginx
apt show nginx

# Cài, gỡ, và dọn gói không còn dùng
sudo apt install -y nginx
sudo apt remove --purge nginx
sudo apt autoremove -y

# Xem gói nào đang chiếm dung lượng lớn nhất
dpkg-query -Wf '${Installed-Size}\t${Package}\n' | sort -rn | head -20
```
{% endcode %}

{% hint style="info" %}
`apt upgrade` không bao giờ gỡ gói; `apt full-upgrade` có thể gỡ gói nếu cần để giải quyết phụ thuộc. Trên production, luôn chạy thử bằng `--dry-run` trước.
{% endhint %}

## Cấu hình mạng và dịch vụ

Debian dùng `systemd`, và từ bản 12 trở đi dùng `systemd-networkd` hoặc NetworkManager tuỳ môi trường cài đặt. Với server tối giản, cấu hình trong `/etc/network/interfaces` vẫn được hỗ trợ qua `ifupdown`.

{% code title="Bash" overflow="wrap" lineNumbers="true" %}
```bash
# Trạng thái dịch vụ
systemctl status ssh
systemctl enable --now ssh

# Xem log của dịch vụ
journalctl -u ssh -n 50 --no-pager

# Xem thông tin phiên bản Debian
cat /etc/debian_version
cat /etc/os-release
```
{% endcode %}

## Bảo mật cơ bản sau khi cài

{% code title="Bash" overflow="wrap" lineNumbers="true" %}
```bash
# Tạo user thường, cấp quyền sudo
adduser nqdev
usermod -aG sudo nqdev

# Chặn đăng nhập root qua SSH
sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
systemctl reload ssh

# Bật tường lửa, chỉ mở cổng cần thiết
apt install -y ufw
ufw default deny incoming
ufw allow 22/tcp
ufw enable
```
{% endcode %}

## Xử lý sự cố thường gặp

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| `apt update` báo `404 Not Found` | Repo đã bị chuyển sang `archive.debian.org` do hết hỗ trợ | Sửa `sources.list` trỏ về archive, hoặc nâng lên bản stable mới |
| `dpkg` bị treo giữa chừng | Cài đặt bị ngắt, lock chưa giải phóng | `dpkg --configure -a`, kiểm tra `/var/lib/dpkg/lock-frontend` |
| Hết dung lượng `/var` | Log và cache gói tích tụ | `apt clean`, giới hạn `journald` bằng `SystemMaxUse` |
| Không resolve được tên miền | `resolv.conf` bị ghi đè | Kiểm tra `systemd-resolved`, cấu hình trong `/etc/systemd/resolved.conf` |

## Liên quan

* [Ubuntu](ubuntu/README.md) — bản phái sinh phổ biến nhất của Debian, dùng cùng hệ thống gói `apt`.
* [Centos 7](centos-7/README.md) — nhánh RHEL, dùng `yum`/`dnf` thay vì `apt`.
* [Tập lệnh Linux hay dùng](tap-lenh-linux-hay-dung/README.md) — bộ lệnh nền tảng dùng chung cho mọi bản phân phối.

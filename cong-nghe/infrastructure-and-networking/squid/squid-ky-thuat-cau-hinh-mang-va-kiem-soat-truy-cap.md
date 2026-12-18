---
description: >-
  Hướng dẫn cấu hình Squid: port, ACL, http_access, cache_dir, cache_peer, proxy
  chain, transparent proxy và bảo mật header.
---

# Squid: Kỹ thuật cấu hình mạng và kiểm soát truy cập

**Squid** là web proxy cache mã nguồn mở, hỗ trợ forward proxy, reverse proxy và HTTP caching. Bài này đi vào **kỹ thuật cấu hình mạng**: khai báo port, ACL, quy tắc `http_access`, cache, proxy chain và một số tuỳ chọn bảo mật thường dùng.

***

## 1. **Các khái niệm quan trọng**

* **ACL (Access Control List)**: định nghĩa tập hợp đối tượng (IP nguồn, domain đích, port, thời gian, URL...) để dùng trong quy tắc truy cập.
* **`http_access`**: cho phép/từ chối truy cập proxy dựa trên ACL. Xử lý **từ trên xuống**, kết quả khớp đầu tiên được áp dụng.
* **`http_port`**: port Squid lắng nghe yêu cầu từ client.
* **`cache_peer`**: proxy cha/an em (parent/sibling) trong chuỗi proxy.
* **`cache_dir` / `cache_mem`**: cấu hình bộ nhớ đệm trên đĩa và RAM.

***

## 2. **Cài đặt nhanh (Ubuntu/Debian)**

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
sudo apt update
sudo apt install -y squid
sudo systemctl enable --now squid
# Kiểm tra trạng thái
sudo systemctl status squid
```
{% endcode %}

Tệp cấu hình chính: `/etc/squid/squid.conf`. Sau mỗi lần sửa, kiểm tra và reload:

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
sudo squid -k parse          # kiểm tra cú pháp
sudo systemctl reload squid  # áp dụng không ngắt kết nối
```
{% endcode %}

***

## 3. **Cấu hình port và tên host**

{% code title="/etc/squid/squid.conf" overflow="wrap" lineNumbers="true" %}
```squid
# Port client kết nối vào proxy
http_port 3128

# Port HTTPS (nếu cần MITM/SSL bump — yêu cầu chứng chỉ riêng)
# https_port 3129 cert=/etc/squid/ssl/squid.pem

# Tên host hiển thị trong thông báo lỗi
visible_hostname proxy.example.com
```
{% endcode %}

* **`http_port`**: có thể thêm `transparent`/`intercept` cho proxy trong suốt (xem mục 9).
* **`visible_hostname`**: tránh Squid tự đoán hostname gây lỗi khi reverse DNS không ổn định.

***

## 4. **ACL: định nghĩa đối tượng**

ACL thường đặt ở đầu file, trước `http_access`. Ví dụ các loại ACL phổ biến:

{% code title="/etc/squid/squid.conf" overflow="wrap" lineNumbers="true" %}
```squid
# Mạng nội bộ được phép dùng proxy
acl localnet src 10.0.0.0/8 172.16.0.0/12 192.168.0.0/16

# localhost
acl localhost src 127.0.0.1/32 ::1

# Port an toàn
acl SSL_ports port 443
acl Safe_ports port 80 443 21 70 210 280 488 591 777 1025-65535

# Phương thức
acl CONNECT method CONNECT

# Domain đích
acl blocked_domains dstdomain .facebook.com .tiktok.com

# URL regex
acl blocked_urls url_regex -i \.(exe|msi|zip)$

# Khung giờ (Thứ 2-6, 08:00-18:00)
acl work_hours time MTWHF 08:00-18:00

# Người dùng đã xác thực (khi bật auth)
# acl authenticated proxy_auth REQUIRED
```
{% endcode %}

* **`src`**: IP nguồn client.
* **`dst`/`dstdomain`**: đích đến.
* **`time`**: `S M T W H F A` = Chủ nhật..Thứ bảy; khung giờ `HH:MM-HH:MM`.
* **`-i`**: không phân biệt hoa thường.

***

## 5. **http_access: thứ tự là tất cả**

Quy tắc được xử lý từ trên xuống; **khớp đầu tiên thắng**. Luôn kết thúc bằng `deny all`.

{% code title="/etc/squid/squid.conf" overflow="wrap" lineNumbers="true" %}
```squid
# Cho phép manager từ localhost
http_access allow localhost manager
http_access deny manager

# Từ chối các port không an toàn
http_access deny !Safe_ports
http_access deny CONNECT !SSL_ports

# Chặn domain/URL trong giờ làm việc
http_access deny blocked_domains work_hours
http_access deny blocked_urls

# Cho phép mạng nội bộ
http_access allow localnet

# Cho phép localhost
http_access allow localhost

# Mặc định từ chối tất cả
http_access deny all
```
{% endcode %}

{% hint style="warning" %}
Luôn đặt `http_access deny all` ở cuối. Nếu thiếu, Squid có thể từ chối toàn bộ hoặc cho phép ngoài ý muốn tuỳ phiên bản.
{% endhint %}

***

## 6. **Caching: cache_dir, cache_mem, refresh_pattern**

{% code title="/etc/squid/squid.conf" overflow="wrap" lineNumbers="true" %}
```squid
# RAM dùng cho cache objects (hot objects)
cache_mem 256 MB

# Cache trên đĩa: ufs, thư mục, dung lượng MB, số thư mục cấp 1, cấp 2
cache_dir ufs /var/spool/squid 10000 16 256

# Kích thước object tối đa được cache
maximum_object_size 512 MB
maximum_object_size_in_memory 128 KB

# Thời gian giữ lại nội dung theo loại
refresh_pattern ^ftp:           1440    20%     10080
refresh_pattern ^gopher:        1440    0%      1440
refresh_pattern -i \.(jpg|jpeg|png|gif|css|js)$ 10080 90% 43200
refresh_pattern .               0       20%     4320
```
{% endcode %}

* **`cache_mem`**: RAM cho "hot" objects, không phải toàn bộ cache.
* **`cache_dir`**: cần `squid -z` để tạo cấu trúc thư mục trước khi chạy.
* **`refresh_pattern`**: `min percent max` (phút).

Tạo thư mục cache lần đầu:

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
sudo squid -z
sudo systemctl restart squid
```
{% endcode %}

***

## 7. **Proxy chain với cache_peer**

Dùng `cache_peer` để chuyển tiếp yêu cầu lên proxy cha (parent) hoặc an em (sibling).

{% code title="Proxy cha (upstream)" overflow="wrap" lineNumbers="true" %}
```squid
# parent: proxy cha, port 3128, ICP 0, no-query, default
cache_peer 10.0.0.1 parent 3128 0 no-query default

# Không kết nối trực tiếp internet; luôn qua parent
never_direct allow all
prefer_direct off
```
{% endcode %}

* **`parent`/`sibling`**: loại peer.
* **`no-query`**: tắt ICP (thường dùng khi không có ICP).
* **`default`**: peer mặc định khi không chọn được peer khác.
* **`never_direct allow all`**: buộc mọi request đi qua parent (hữu ích khi firewall chặn direct).
* **`cache_peer_access`**: giới hạn peer theo ACL:

{% code title="Giới hạn peer" overflow="wrap" lineNumbers="true" %}
```squid
acl edge_proxy src 192.168.1.10/32
cache_peer_access 10.0.0.1 allow edge_proxy
cache_peer_access 10.0.0.1 deny all
```
{% endcode %}

Chuỗi nhiều tier (edge → regional → internet) đặt `cache_peer` ở mỗi tier và `never_direct allow all` để ép đi qua chain.

***

## 8. **Xác thực người dùng (Basic Auth)**

{% code title="/etc/squid/squid.conf" overflow="wrap" lineNumbers="true" %}
```squid
# Backend xác thực (ncsa_auth)
auth_param basic program /usr/lib/squid/basic_ncsa_auth /etc/squid/passwd
auth_param basic children 5
auth_param basic realm Squid Proxy
auth_param basic credentialsttl 2 hours

acl authenticated proxy_auth REQUIRED
http_access allow authenticated localnet
http_access deny all
```
{% endcode %}

Tạo file mật khẩu:

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
sudo apt install -y apache2-utils
sudo htpasswd -c /etc/squid/passwd alice
sudo systemctl reload squid
```
{% endcode %}

***

## 9. **Proxy trong suốt (Transparent/Intercept)**

Dùng khi client không cấu hình proxy thủ công; traffic được redirect (iptables/nftables) vào Squid.

{% code title="/etc/squid/squid.conf" overflow="wrap" lineNumbers="true" %}
```squid
# Intercept mode (Linux netfilter)
http_port 3128 intercept

# TPROXY (giữ IP client gốc) — cần kernel hỗ trợ
# http_port 3129 tproxy
```
{% endcode %}

Ví dụ redirect port 80/443 về Squid (iptables):

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 80  -j REDIRECT --to-port 3128
sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 443 -j REDIRECT --to-port 3128
```
{% endcode %}

{% hint style="info" %}
Intercept HTTPS yêu cầu SSL bump (MITM) và cài chứng chỉ CA vào client; cân nhắc pháp lý/chính sách trước khi bật.
{% endhint %}

***

## 10. **Bảo mật header & ẩn danh**

{% code title="/etc/squid/squid.conf" overflow="wrap" lineNumbers="true" %}
```squid
# Ẩn IP client khỏi header X-Forwarded-For
forwarded_for off

# Xoá header Via và From
via off
```
{% endcode %}

* **`forwarded_for off`**: Squid không thêm `X-Forwarded-For` (hoặc thêm `unknown`).
* **`via off`**: không thêm header `Via`.

***

## 11. **Logging**

{% code title="/etc/squid/squid.conf" overflow="wrap" lineNumbers="true" %}
```squid
# Access log
access_log /var/log/squid/access.log squid

# Cache log
cache_log /var/log/squid/cache.log

# Store log
cache_store_log /var/log/squid/store.log
```
{% endcode %}

Theo dõi thời gian thực:

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
sudo tail -f /var/log/squid/access.log
```
{% endcode %}

***

## 12. **Ví dụ cấu hình hoàn chỉnh (forward proxy nội bộ)**

{% code title="/etc/squid/squid.conf" overflow="wrap" lineNumbers="true" %}
```squid
visible_hostname proxy.example.com
http_port 3128

acl localnet src 10.0.0.0/8 172.16.0.0/12 192.168.0.0/16
acl localhost src 127.0.0.1/32 ::1
acl SSL_ports port 443
acl Safe_ports port 80 443 21 70 210 280 488 591 777 1025-65535
acl CONNECT method CONNECT

http_access allow localhost manager
http_access deny manager
http_access deny !Safe_ports
http_access deny CONNECT !SSL_ports
http_access allow localnet
http_access allow localhost
http_access deny all

cache_mem 256 MB
cache_dir ufs /var/spool/squid 10000 16 256
maximum_object_size 512 MB
refresh_pattern -i \.(jpg|jpeg|png|gif|css|js)$ 10080 90% 43200
refresh_pattern . 0 20% 4320

forwarded_for off
via off

access_log /var/log/squid/access.log squid
```
{% endcode %}

Áp dụng:

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
sudo squid -k parse
sudo squid -z
sudo systemctl restart squid
```
{% endcode %}

***

## 13. **Kết luận**

Squid mạnh ở khả năng kiểm soát truy cập qua ACL/`http_access`, cache linh hoạt và proxy chain. Khi cấu hình, hãy nhớ: **thứ tự http_access quan trọng**, luôn kết thúc bằng `deny all`, và kiểm tra cú pháp bằng `squid -k parse` trước khi reload.

{% code title="Tài liệu tham khảo:" lineNumbers="true" %}
```text
- https://www.squid-cache.org/Doc/config/
- https://wiki.squid-cache.org/SquidFaq/
```
{% endcode %}
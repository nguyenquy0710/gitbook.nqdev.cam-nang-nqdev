---
description: >-
  OpenVPN: VPN mã nguồn mở dùng TLS để mã hoá toàn bộ lưu lượng — kiến trúc
  client/server, cấu hình server.conf, cấp phát chứng chỉ và xử lý sự cố.
---

# OpenVPN

**OpenVPN** là giải pháp VPN mã nguồn mở hoạt động ở tầng ứng dụng, dùng TLS để thiết lập kênh mã hoá giữa client và server. Khác với WireGuard (gọn, chỉ UDP, cấu hình tối giản), OpenVPN linh hoạt hơn: chạy được trên TCP, đi xuyên qua proxy, có hệ thống plugin và xác thực đa dạng — đổi lại cấu hình phức tạp và hiệu năng thấp hơn.

## So sánh nhanh với WireGuard

| Tiêu chí | OpenVPN | WireGuard |
|---|---|---|
| Giao thức | TLS trên UDP/TCP | UDP, dựa trên Noise |
| Độ phức tạp cấu hình | Trung bình → cao (chứng chỉ, PKI) | Thấp (trao đổi khoá công khai) |
| Hiệu năng | Thấp hơn, nhất là trên TCP | Cao, ít mã nguồn |
| Xuyên proxy / firewall chặt | Tốt (nhờ TCP 443) | Kém hơn |
| Xác thực | Chứng chỉ, username/password, MFA, plugin | Chỉ khoá công khai |
| Phù hợp | Client cũ, môi trường mạng hạn chế, cần MFA | Kết nối site-to-site, client hiện đại |

Nếu cả hai đầu đều là hệ thống bạn kiểm soát và mạng không chặn UDP, [WireGuard](wireguard/README.md) thường là lựa chọn tốt hơn. OpenVPN vẫn cần khi phải đi qua proxy doanh nghiệp hoặc cần xác thực tập trung.

## Kiến trúc

* **Server** giữ CA, chứng chỉ server và danh sách chứng chỉ client đã thu hồi (CRL).
* **Client** có chứng chỉ riêng, kết nối tới server và nhận địa chỉ trong dải mạng ảo.
* **PKI** (Public Key Infrastructure) là phần dễ sai nhất: mỗi client cần một cặp khoá + chứng chỉ do CA của bạn ký.

## Cài đặt

Trên Debian/Ubuntu:

{% code title="Bash" overflow="wrap" lineNumbers="true" %}
```bash
sudo apt update
sudo apt install -y openvpn easy-rsa

# Tạo thư mục PKI riêng, không dùng mẫu mặc định trong /usr/share
make-cadir ~/openvpn-ca
cd ~/openvpn-ca
```
{% endcode %}

## Dựng PKI bằng easy-rsa

{% code title="Bash" overflow="wrap" lineNumbers="true" %}
```bash
# Khởi tạo PKI và CA (easy-rsa 3.x)
./easyrsa init-pki
./easyrsa build-ca nopass

# Chứng chỉ server
./easyrsa gen-req server nopass
./easyrsa sign-req server server

# Chứng chỉ client (làm lại cho từng client)
./easyrsa gen-req client01 nopass
./easyrsa sign-req client client01

# Tham số Diffie-Hellman và khoá tls-crypt
./easyrsa gen-dh
openvpn --genkey secret ta.key
```
{% endcode %}

{% hint style="warning" %}
`build-ca nopass` tạo CA không có mật khẩu — tiện cho lab nhưng rủi ro trên production. Với hệ thống thật, hãy đặt mật khẩu cho CA và lưu khoá CA tách khỏi máy server VPN.
{% endhint %}

## Cấu hình server

{% code title="server.conf" overflow="wrap" lineNumbers="true" %}
```conf
port 1194
proto udp
dev tun

ca   /etc/openvpn/pki/ca.crt
cert /etc/openvpn/pki/issued/server.crt
key  /etc/openvpn/pki/private/server.key
dh   /etc/openvpn/pki/dh.pem
tls-crypt /etc/openvpn/ta.key

server 10.8.0.0 255.255.255.0
ifconfig-pool-persist /var/log/openvpn/ipp.txt

push "redirect-gateway def1 bypass-dhcp"
push "dhcp-option DNS 1.1.1.1"
push "dhcp-option DNS 8.8.8.8"

keepalive 10 120
cipher AES-256-GCM
auth SHA256
user nobody
group nogroup
persist-key
persist-tun

status /var/log/openvpn/openvpn-status.log
verb 3
explicit-exit-notify 1
```
{% endcode %}

Bật IP forwarding và NAT để client đi ra Internet qua server:

{% code title="Bash" overflow="wrap" lineNumbers="true" %}
```bash
# Bật forwarding
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-openvpn.conf
sudo sysctl --system

# NAT cho dải mạng VPN (thay eth0 bằng interface ra Internet thực tế)
sudo iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE

# Khởi động và bật cùng hệ thống
sudo systemctl enable --now openvpn@server
sudo systemctl status openvpn@server
```
{% endcode %}

## Cấu hình client

{% code title="client01.ovpn" overflow="wrap" lineNumbers="true" %}
```conf
client
dev tun
proto udp
remote vpn.example.com 1194
resolv-retry infinite
nobind
persist-key
persist-tun
remote-cert-tls server
cipher AES-256-GCM
auth SHA256
verb 3

<ca>
...nội dung ca.crt...
</ca>
<cert>
...nội dung client01.crt...
</cert>
<key>
...nội dung client01.key...
</key>
<tls-crypt>
...nội dung ta.key...
</tls-crypt>
```
{% endcode %}

Nhúng chứng chỉ vào file `.ovpn` giúp người dùng chỉ cần một file duy nhất — nhưng file đó chứa khoá riêng, phải chuyển qua kênh an toàn.

## Thu hồi quyền truy cập

Khi một client bị mất máy hoặc nhân sự rời đi, thu hồi chứng chỉ ngay:

{% code title="Bash" overflow="wrap" lineNumbers="true" %}
```bash
cd ~/openvpn-ca
./easyrsa revoke client01
./easyrsa gen-crl
sudo cp pki/crl.pem /etc/openvpn/pki/crl.pem
sudo chmod 644 /etc/openvpn/pki/crl.pem
sudo systemctl restart openvpn@server
```
{% endcode %}

Và thêm `crl-verify /etc/openvpn/pki/crl.pem` vào `server.conf` nếu chưa có.

## Xử lý sự cố thường gặp

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| Kết nối được nhưng không ra Internet | Thiếu NAT hoặc chưa bật `ip_forward` | Kiểm tra `sysctl net.ipv4.ip_forward`, thêm rule `MASQUERADE` |
| `TLS handshake failed` | Chứng chỉ client không do CA của server ký, hoặc sai giờ hệ thống | So sánh CA hai bên, kiểm tra `date` trên cả hai máy |
| `Cannot open TUN/TAP dev` | Thiếu module `tun` hoặc chạy trong container thiếu `--cap-add=NET_ADMIN` | `modprobe tun`, cấp đủ capability |
| Kết nối rớt sau vài phút | Thiếu `keepalive` hoặc NAT timeout trên router | Giữ `keepalive 10 120`, giảm `udp-timeout` ở firewall |
| Chậm bất thường | Đang dùng `proto tcp` trên mạng có mất gói | Chuyển về UDP nếu mạng cho phép |

{% hint style="info" %}
Nếu OpenVPN phải đi qua proxy chỉ cho phép HTTPS, đổi sang `proto tcp` và `port 443` là cách phổ biến nhất để vượt qua. Đánh đổi là hiệu năng giảm do hiện tượng TCP-over-TCP.
{% endhint %}

## Liên quan

* [WireGuard](wireguard/README.md) — lựa chọn hiện đại, nhẹ hơn cho cùng mục đích.
* [Tailscale](tailscale/README.md) — VPN dựa trên WireGuard, không cần mở cổng.
* [VPN](README.md) — so sánh tổng quan các giải pháp trong mục này.

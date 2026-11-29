---
description: >-
  Hạ tầng mạng: NGINX, HAProxy, VPN (WireGuard, OpenVPN, Tailscale), SSL với
  acme.sh và các công cụ mạng — reverse proxy, cân bằng tải, bảo mật kết nối.
---

# Infrastructure & Networking

Mục này gom các bài viết về **hạ tầng mạng** — reverse proxy, cân bằng tải, VPN, chứng chỉ SSL và các công cụ hỗ trợ vận hành hệ thống phân tán.

## Nội dung trong mục

* [NGINX Plus](nginx-plus/README.md)
* [HAProxy](haproxy/README.md)
* [VPN](vpn/README.md)
  * [WireGuard](vpn/wireguard/README.md)
  * [OpenVPN](vpn/openvpn.md)
  * [Tailscale](vpn/tailscale/README.md)
* [ACME.sh](acme.sh/README.md)
* [NTP - Secure Timeserver](ntp-secure-timeserver/README.md)
* [Localtunnel](localtunnel/README.md)
* [Tự tin làm chủ mạng lưới: Cẩm nang tính toán địa chỉ IP từ A đến Z](tu-tin-lam-chu-mang-luoi-cam-nang-tinh-toan-dia-chi-ip-tu-a-den-z.md)

## Gợi ý lộ trình

Nắm chắc cách tính địa chỉ IP và subnet trước khi động vào cấu hình proxy hay VPN — phần lớn lỗi kết nối bắt nguồn từ hiểu sai dải mạng. Sau đó đi theo thứ tự NGINX/HAProxy (lớp 7) → VPN (lớp 3–4) → ACME.sh để tự động hoá chứng chỉ.

---
description: >-
  Chạy Airbyte bằng Docker Compose: yêu cầu tài nguyên, biến môi trường, cài đặt,
  nâng cấp, backup và các lỗi thường gặp khi tự host.
---

# Docker Compose

Cách nhanh nhất để tự host **Airbyte** là dùng Docker Compose chính thức của họ. Toàn bộ nền tảng (server API, worker, scheduler, database, Temporal) chạy trong một nhóm container, nên yêu cầu tài nguyên cao hơn một ứng dụng thông thường.

{% hint style="success" %}
Các hướng dẫn này đã được thử nghiệm trên **MacOS**, **Windows 10** và **Ubuntu 22.04**.
{% endhint %}

## Yêu cầu tài nguyên

| Thành phần | Tối thiểu | Khuyến nghị |
|---|---|---|
| CPU | 2 core | 4 core trở lên |
| RAM | 4 GB | 8 GB trở lên |
| Ổ đĩa | 10 GB | 30 GB trở lên (tuỳ lượng dữ liệu đồng bộ) |
| Docker | Engine 20.10+ | Engine 24+ |
| Docker Compose | v2 | v2 |

Trên máy cá nhân, cấu hình dưới ngưỡng này thường dẫn tới container `worker` bị OOM-kill giữa lúc đang sync.

## Cài đặt

{% code title="Bash" overflow="wrap" lineNumbers="true" %}
```bash
# Tải file compose chính thức
mkdir -p ~/airbyte && cd ~/airbyte
curl -LO https://raw.githubusercontent.com/airbytehq/airbyte/master/docker-compose.yaml

# Chạy nền
docker compose up -d

# Theo dõi quá trình khởi động (lần đầu mất vài phút để init DB)
docker compose ps
docker compose logs -f --tail=100
```
{% endcode %}

Khi tất cả service ở trạng thái `healthy`, mở `http://localhost:8000` để vào giao diện.

## Biến môi trường quan trọng

Đặt trong file `.env` cùng thư mục với `docker-compose.yaml`:

{% code title=".env" overflow="wrap" lineNumbers="true" %}
```dotenv
# Phiên bản image — ghim cố định để tránh nâng cấp ngoài ý muốn
VERSION=1.5.0

# Khoá bí mật cho Basic Auth của giao diện (bắt buộc nếu mở ra Internet)
BASIC_AUTH_USERNAME=nqdev
BASIC_AUTH_PASSWORD=doi_ngay_mat_khau_nay

# Database của Airbyte
DATABASE_USER=airbyte
DATABASE_PASSWORD=doi_ngay_mat_khau_nay
DATABASE_DB=airbyte

# Tránh Airbyte tự kiểm tra phiên bản mới
AUTO_UPDATE=false
```
{% endcode %}

{% hint style="warning" %}
Không bao giờ mở cổng `8000` ra Internet mà không bật Basic Auth hoặc đặt sau reverse proxy có xác thực. Giao diện Airbyte chứa toàn bộ thông tin kết nối nguồn dữ liệu.
{% endhint %}

## Cấu trúc container

| Container | Vai trò |
|---|---|
| `airbyte-server` | API và giao diện web |
| `airbyte-worker` | Thực thi connector, nơi tốn CPU/RAM nhất |
| `airbyte-scheduler` | Lên lịch các lần sync |
| `airbyte-db` | PostgreSQL lưu metadata (không lưu dữ liệu đồng bộ) |
| `temporal` + `temporal-db` | Điều phối workflow |
| `airbyte-connector-builder-server` | Phục vụ connector CDK |

Dữ liệu đồng bộ **không** nằm trong các container này — nó đi trực tiếp từ nguồn tới đích theo cấu hình connection.

## Nâng cấp

{% code title="Bash" overflow="wrap" lineNumbers="true" %}
```bash
cd ~/airbyte

# Sao lưu metadata trước khi nâng cấp
docker compose exec db pg_dump -U airbyte airbyte > backup-$(date +%F).sql

# Đổi VERSION trong .env, sau đó
docker compose pull
docker compose up -d
```
{% endcode %}

Airbyte chạy migration tự động khi container server khởi động. Vì vậy **luôn sao lưu database trước khi nâng cấp** — downgrade không được hỗ trợ chính thức.

## Sao lưu và phục hồi

{% code title="Bash" overflow="wrap" lineNumbers="true" %}
```bash
# Sao lưu toàn bộ metadata
docker compose exec db pg_dump -U airbyte -Fc airbyte > airbyte-$(date +%F).dump

# Phục hồi vào instance mới (sau khi đã docker compose up -d)
docker compose exec -T db pg_restore -U airbyte -d airbyte --clean --if-exists < airbyte-2026-01-01.dump
```
{% endcode %}

Sao lưu định kỳ bằng cron và giữ ít nhất 7 bản gần nhất.

## Xử lý sự cố thường gặp

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| Giao diện trắng, `server` restart liên tục | `airbyte-db` chưa sẵn sàng | `docker compose logs db`, đợi init xong rồi `up -d` lại |
| Sync dừng giữa chừng, `worker` exit code 137 | Hết RAM (OOM kill) | Tăng RAM hoặc giảm batch size của connector |
| Lỗi `database "airbyte" does not exist` | Volume cũ từ phiên bản trước | Xoá volume `airbyte_db` rồi khởi động lại (mất metadata) |
| Cổng 8000 đã bị chiếm | Ứng dụng khác đang dùng | Đổi mapping cổng trong `docker-compose.yaml` |
| Sync chậm dần theo thời gian | Bảng log/attempt tích tụ | Dọn lịch sử job cũ trong Settings, hoặc giới hạn retention |

## Liên quan

* [Airbyte](README.md) — giới thiệu nền tảng và các connector phổ biến.
* [Công cụ ETL Tools List & Software](../cong-cu-etl-tools-list-and-software.md) — so sánh Airbyte với các công cụ ETL khác.
* [Docker: Dockerfile, Compose và Services](../../../container-and-infra/docker/README.md) — kiến thức nền về Compose.

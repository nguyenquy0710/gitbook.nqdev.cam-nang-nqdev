---
description: >-
  Container và hạ tầng: Docker, Podman, Kubernetes, caching với Redis/Varnish —
  đóng gói, điều phối và tối ưu hiệu năng hệ thống.
---

# Container & Infra

Mục này gom các bài viết về **container và hạ tầng chạy ứng dụng** — đóng gói image, điều phối container và các lớp caching giúp giảm tải cho backend.

## Nội dung trong mục

* [Docker](docker/README.md)
  * [Docker HUB](docker/docker-hub/README.md)
  * [Native Apps](docker/native-apps/README.md)
* [Podman](podman/README.md)
* [Kubernetes](kubernetes/README.md)
* [Caching](caching/README.md)
  * [Redis](caching/redis/README.md)
  * [Varnish Cache](caching/varnish-cache/README.md)

## Gợi ý lộ trình

Đi theo thứ tự Docker → Podman → Kubernetes để hiểu từ đóng gói một container, chạy rootless, tới điều phối nhiều container trên cluster. Phần [Caching](caching/README.md) nên đọc sau khi đã có hệ thống chạy thật, vì lúc đó bạn mới thấy rõ điểm nghẽn cần cache.

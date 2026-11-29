---
description: >-
  Chạy ứng dụng native trong container: Tini làm PID 1 và các lưu ý về signal,
  zombie process.
---

# Native Apps

Khi đóng gói ứng dụng không viết cho container, có những chi tiết dễ bỏ qua: **ai là PID 1**, signal được chuyển tiếp thế nào và tiến trình con có bị bỏ rơi.

## Nội dung trong mục

* [Tini](tini/README.md)

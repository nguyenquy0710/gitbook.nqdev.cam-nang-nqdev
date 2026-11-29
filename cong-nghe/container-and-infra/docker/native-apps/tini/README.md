---
description: >-
  Tini: init tối giản cho container, xử lý signal và dọn zombie — vì sao gần như
  container nào cũng nên dùng.
---

# Tini

**Tini** là init nhỏ gọn chạy như PID 1 trong container: nhận signal từ Docker và chuyển cho tiến trình con, đồng thời reaping tiến trình zombie.

## Nội dung trong mục

* [Tini là gì? Vì sao gần như mọi container đều nên dùng?](tini-la-gi-vi-sao-gan-nhu-moi-container-deu-nen-dung.md)

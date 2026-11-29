---
description: >-
  Cơ sở dữ liệu quan hệ và phi quan hệ: SQL Server, Elasticsearch, PostgreSQL và
  Percona PMM — thiết kế, tối ưu truy vấn và giám sát hiệu năng.
---

# Databases

Mục này gom các bài viết về **cơ sở dữ liệu** — từ thiết kế schema, tối ưu truy vấn tới giám sát và xử lý sự cố trên môi trường production.

## Nội dung trong mục

* [SQL Server](sql-server/README.md)
  * [SQL Server Basics](sql-server/sql-server-basics.md)
  * [SQL Server: DBCC](sql-server/sql-server-dbcc/README.md)
  * [SQL Server Replication](sql-server/sql-server-replication/README.md)
  * [SQL Server: Tập lệnh](sql-server/sql-server-tap-lenh/README.md)
  * [SQL Server: Error Code](sql-server/sql-server-error-code/README.md)
* [Elasticsearch](elasticsearch/README.md)
  * [\_reindex](elasticsearch/_reindex/README.md)
  * [\_transform](elasticsearch/_transform.md)
* [PostgreSQL](postgresql/README.md)
* [Percona PMM](percona-pmm/README.md)

## Gợi ý lộ trình

Bắt đầu với [SQL Server Basics](sql-server/sql-server-basics.md) nếu bạn làm việc với hệ sinh thái Microsoft, sau đó đọc nhóm [DBCC](sql-server/sql-server-dbcc/README.md) để biết cách chẩn đoán khi hệ thống chậm. Với Elasticsearch, [\_reindex](elasticsearch/_reindex/README.md) là bài nên đọc trước khi thay đổi mapping trong production.

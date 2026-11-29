---
description: >-
  Lỗi SQL Server 14151 (Severity 18) ở replication agent: nguyên nhân, cách đọc
  log distribution và các bước khắc phục.
---

# SQL Server Error : 14151, Severity: 18. Replication agent

Đây là lỗi thường gặp trong **SQL Server Replication**: một agent (snapshot, log reader hoặc distribution) dừng lại và ghi vào log sự kiện của agent. Bản thân mã 14151 chỉ cho biết *agent đã thất bại*, nguyên nhân thật nằm ở dòng log ngay trước hoặc sau nó.

## Ngữ cảnh xuất hiện

Lỗi xuất hiện trong các tình huống:

* Agent không kết nối được tới distributor hoặc subscriber.
* Tài khoản chạy agent mất quyền trên database `distribution`.
* Bản snapshot hết hạn hoặc file snapshot bị xoá trước khi subscriber đọc.
* Distribution database đầy, hoặc job dọn dẹp replication không chạy.

Thông báo điển hình:

```text
Replication agent failed. (Source: MSSQL_REPL, Error number: MSSQL_REPL-2147200989)
```

## Đọc log để tìm nguyên nhân gốc

Mã 14151 không tự nói lý do. Truy vấn lịch sử agent trong database `distribution`:

```sql
USE distribution;

-- Trạng thái các agent
SELECT * FROM distribution..MSdistribution_agents;

-- Lịch sử chạy gần nhất
SELECT TOP(100) * FROM distribution..MSdistribution_history ORDER BY time DESC;

-- Lỗi replication được ghi nhận
SELECT TOP(100) * FROM distribution..MSrepl_errors ORDER BY time DESC;

-- Log reader agent
SELECT TOP(100) * FROM distribution..MSlogreader_history ORDER BY time DESC;
```

Đọc cột `comments` của các bảng trên — đó là nơi chứa thông báo lỗi cụ thể. Nếu `comments` trống, xem thêm file log của agent trong thư mục `C:\Program Files\Microsoft SQL Server\<instance>\ReplData\` hoặc output của job tương ứng trong SQL Server Agent.

## Các nguyên nhân thường gặp

| Triệu chứng trong log | Nguyên nhân | Cách xử lý |
|---|---|---|
| `Login failed for user` | Tài khoản agent sai hoặc mất quyền | Kiểm tra login trong `MSdistribution_agents` (`job_login`), cấp lại quyền `db_owner` trên distributor |
| `The process could not connect to Subscriber` | Subscriber không truy cập được, firewall, hoặc SQL Browser tắt | Kiểm tra cổng 1433, tên instance, alias SQL Native Client |
| `Snapshot is not available` | Snapshot hết hạn hoặc thư mục snapshot bị xoá | Chạy lại snapshot agent, tăng retention |
| `Could not find stored procedure` | Schema subscriber lệch với publisher | Tạo lại subscription hoặc chạy `sp_scriptpublicationcustomprocs` |
| `The distribution agent failed to create temporary files` | Ổ đĩa chứa `ReplData` hết dung lượng | Giải phóng ổ đĩa, chuyển working directory sang volume khác |

## Quy trình khắc phục

1. **Xác định agent lỗi** — xem `MSdistribution_agents` để biết đang lỗi ở publication nào.
2. **Đọc `comments` mới nhất** trong bảng history tương ứng.
3. **Kiểm tra kết nối** từ distributor tới publisher/subscriber bằng `sqlcmd -S <server> -E`.
4. **Kiểm tra dung lượng** database `distribution` và ổ chứa thư mục snapshot.
5. **Khởi động lại agent** sau khi sửa nguyên nhân:

```sql
-- Xem job của agent
USE msdb;
EXEC dbo.sp_help_job @job_name = N'<server>-<publication>-<subscriber>-1';

-- Chạy lại job
EXEC dbo.sp_start_job @job_name = N'<server>-<publication>-<subscriber>-1';
```

## Phòng ngừa

* Giám sát job replication qua **Replication Monitor** thay vì đợi đến khi lỗi.
* Bật cảnh báo khi agent không chạy trong khoảng thời gian dự kiến.
* Giữ thư mục snapshot trên volume còn nhiều dung lượng trống.
* Chạy job `Replication agents checkup` định kỳ để phát hiện agent chết im lặng.

## Liên quan

* [SQL Server Replication](../sql-server-replication/README.md) — tổng quan mô hình publisher/distributor/subscriber.
* [Mã lỗi SQL Server](README.md) — danh sách các mã lỗi khác trong mục này.

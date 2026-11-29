---
description: >-
  DBCC SHOW_STATISTICS: đọc histogram và density để biết vì sao SQL Server chọn
  sai execution plan, kèm cách đọc từng cột và khi nào cần UPDATE STATISTICS.
---

# DBCC SHOW\_STATISTICS

`DBCC SHOW_STATISTICS` trả về ba tập kết quả mô tả **thống kê (statistics)** mà SQL Server đang dùng cho một index hoặc một cột: header, density vector và histogram. Đây là lệnh bắt buộc phải chạy khi nghi ngờ optimizer chọn sai execution plan.

## Cú pháp

{% code title="SQL" overflow="wrap" lineNumbers="true" %}
```sql
DBCC SHOW_STATISTICS (N'tên_bảng', N'tên_statistics') WITH <option>;
```
{% endcode %}

Các `option` hay dùng:

| Option | Ý nghĩa |
|---|---|
| `STAT_HEADER` | Chỉ trả về phần header (số dòng, số bước histogram, ngày cập nhật) |
| `DENSITY_VECTOR` | Chỉ trả về độ chọn lọc (selectivity) theo tổ hợp cột |
| `HISTOGRAM` | Chỉ trả về histogram phân bố giá trị |
| `NO_INFOMSGS` | Ẩn các thông báo không cần thiết |

Bỏ hẳn `WITH` sẽ trả về cả ba tập kết quả.

## Ví dụ thực tế

{% code title="SQL" overflow="wrap" lineNumbers="true" %}
```sql
-- Xem toàn bộ thống kê của index clustered trên bảng DonHang
DBCC SHOW_STATISTICS (N'DonHang', N'PK_DonHang') WITH NO_INFOMSGS;

-- Chỉ xem header để kiểm tra thống kê có bị cũ không
DBCC SHOW_STATISTICS (N'DonHang', N'PK_DonHang') WITH STAT_HEADER;
```
{% endcode %}

## Đọc phần header

| Cột | Ý nghĩa | Dấu hiệu cần chú ý |
|---|---|---|
| `Updated` | Lần cuối thống kê được cập nhật | Cũ hơn nhiều so với thời điểm dữ liệu thay đổi mạnh |
| `Rows` | Số dòng tại thời điểm lấy thống kê | Lệch lớn so với `COUNT(*)` thực tế |
| `Rows Sampled` | Số dòng được lấy mẫu | Quá nhỏ so với `Rows` khiến histogram thiếu chính xác |
| `Steps` | Số bước trong histogram (tối đa 200) | Chạm trần 200 với cột nhiều giá trị phân biệt |
| `No Recompute` | Thống kê có bị khoá cập nhật không | `Yes` là nguyên nhân phổ biến của plan sai kéo dài |

## Đọc histogram

Mỗi dòng trong histogram là một "bước" (step) đại diện cho một khoảng giá trị:

* `RANGE_HI_KEY`: giá trị biên trên của bước.
* `RANGE_ROWS`: số dòng nằm giữa bước trước và giá trị biên này.
* `EQ_ROWS`: số dòng **bằng đúng** `RANGE_HI_KEY`.
* `DISTINCT_RANGE_ROWS`: số giá trị phân biệt trong khoảng.
* `AVG_RANGE_ROWS`: số dòng trung bình cho mỗi giá trị phân biệt trong khoảng.

Cách đọc nhanh: nếu truy vấn lọc theo một giá trị cụ thể, optimizer ước lượng dựa trên `EQ_ROWS`. Nếu `EQ_ROWS` lớn bất thường ở một giá trị (dữ liệu lệch — skewed), plan cho giá trị đó sẽ khác hẳn các giá trị còn lại. Đây chính là lý do một số tham số chạy nhanh, số khác rất chậm.

## Đọc density vector

`Density` là nghịch đảo của số giá trị phân biệt trung bình: giá trị càng nhỏ thì cột càng chọn lọc tốt. `All Density` dùng cho tổ hợp nhiều cột, còn các dòng có `RANGE_HI_KEY` là mật độ của từng cột riêng lẻ trong tổ hợp đó.

{% hint style="warning" %}
Đừng dùng `Density` để ước lượng số dòng trả về khi biết trước giá trị cụ thể — hãy dùng `EQ_ROWS` trong histogram. Density chỉ phù hợp cho ước lượng "trung bình" khi không biết giá trị.
{% endhint %}

## Khi nào cần cập nhật thống kê

{% code title="SQL" overflow="wrap" lineNumbers="true" %}
```sql
-- Cập nhật thống kê cho một bảng (mặc định lấy mẫu)
UPDATE STATISTICS DonHang;

-- Cập nhật với mẫu đầy đủ khi dữ liệu lệch mạnh
UPDATE STATISTICS DonHang WITH FULLSCAN;

-- Cập nhật toàn bộ database
EXEC sp_updatestats;
```
{% endcode %}

Chỉ nên `FULLSCAN` cho bảng quan trọng và có dữ liệu lệch — chi phí đọc toàn bảng có thể lớn trên hệ thống đang chạy.

## Xử lý sự cố thường gặp

| Hiện tượng | Nguyên nhân | Hướng xử lý |
|---|---|---|
| `Rows` lệch xa `COUNT(*)` | Thống kê cũ, hoặc vừa `TRUNCATE`/bulk load | `UPDATE STATISTICS ... WITH FULLSCAN` |
| Một tham số chậm, các tham số khác nhanh | Dữ liệu lệch, plan bị "khoá" theo tham số đầu tiên | Cân nhắc `OPTION (RECOMPILE)` hoặc plan guide |
| `Steps` luôn bằng 200 | Cột có nhiều giá trị phân biệt gấp nhiều lần 200 | Tăng sample, hoặc tạo filtered statistics cho khoảng giá trị hay dùng |
| `No Recompute = Yes` | Thống kê được tạo bằng `NORECOMPUTE` | Bỏ cờ rồi cập nhật lại |

## Liên quan

* [DBCC SQLPERF](dbcc-sqlperf.md) — kiểm tra dung lượng transaction log.
* [SQL Server: DBCC](README.md) — danh sách đầy đủ các lệnh DBCC trong mục này.

---
description: >-
  Elasticsearch _transform: tổng hợp dữ liệu từ index nguồn sang index đích theo
  lịch, cú pháp API, pivot, latest, chạy thử và xử lý sự cố.
---

# \_transform

`_transform` là API của Elasticsearch dùng để **sao chép và tổng hợp dữ liệu** từ một index nguồn sang một index đích, chạy liên tục hoặc theo lịch. Khác với `_reindex` (chép nguyên document), `_transform` cho phép gộp nhóm, tính toán và giữ lại bản ghi mới nhất — nhờ đó dashboard và báo cáo không phải quét toàn bộ dữ liệu thô mỗi lần truy vấn.

## Khi nào nên dùng

* Dữ liệu thô rất lớn nhưng báo cáo chỉ cần số liệu tổng hợp theo ngày/tháng.
* Cần một index "đã làm sạch" để truy vấn nhanh thay vì aggregate trên hàng chục triệu document.
* Cần giữ trạng thái mới nhất của mỗi entity (ví dụ: trạng thái đơn hàng sau mọi lần cập nhật).

{% hint style="warning" %}
`_transform` ghi vào index **đích** do nó tạo. Không dùng index đích cho mục đích ghi khác, nếu không dữ liệu sẽ bị ghi đè ở lần chạy kế tiếp.
{% endhint %}

## Hai chế độ hoạt động

| Chế độ | Đặc điểm | Dùng khi |
|---|---|---|
| `pivot` | Gộp nhóm theo trường, tính toán metric (avg, max, sum, scripted) | Báo cáo, thống kê tổng hợp |
| `latest` | Giữ document mới nhất theo một trường sắp xếp cho mỗi khoá nhóm | Bảng trạng thái hiện tại |

## Tạo transform kiểu pivot

{% code title="JSON" overflow="wrap" lineNumbers="true" %}
```json
PUT _transform/tong-don-hang-theo-ngay
{
  "source": {
    "index": "don-hang"
  },
  "dest": {
    "index": "bao-cao-don-hang-ngay"
  },
  "pivot": {
    "group_by": {
      "ngay": {
        "date_histogram": {
          "field": "tao_luc",
          "calendar_interval": "day"
        }
      },
      "kenh_ban": {
        "terms": {
          "field": "kenh"
        }
      }
    },
    "aggregations": {
      "doanh_thu": {
        "sum": {
          "field": "gia_tri"
        }
      },
      "so_don": {
        "value_count": {
          "field": "ma_don"
        }
      },
      "gia_tri_lon_nhat": {
        "max": {
          "field": "gia_tri"
        }
      }
    }
  },
  "frequency": "5m",
  "sync": {
    "time": {
      "field": "tao_luc",
      "delay": "60s"
    }
  },
  "description": "Tổng hợp doanh thu và số đơn theo ngày và kênh bán"
}
```
{% endcode %}

Các tham số quan trọng:

* `frequency`: khoảng cách giữa hai lần chạy. Đặt quá nhỏ sẽ tạo nhiều lần quét không cần thiết.
* `sync.time.field`: trường thời gian dùng để chỉ xử lý document mới, tránh quét lại toàn bộ index.
* `sync.time.delay`: độ trễ chờ dữ liệu đến muộn (late-arriving data) trước khi tính.

## Tạo transform kiểu latest

{% code title="JSON" overflow="wrap" lineNumbers="true" %}
```json
PUT _transform/trang-thai-don-hang-moi-nhat
{
  "source": {
    "index": "don-hang-lich-su"
  },
  "dest": {
    "index": "don-hang-hien-tai"
  },
  "latest": {
    "unique_key": ["ma_don"],
    "sort": "cap_nhat_luc"
  },
  "frequency": "1m",
  "sync": {
    "time": {
      "field": "cap_nhat_luc",
      "delay": "30s"
    }
  }
}
```
{% endcode %}

## Kiểm tra trước khi chạy thật

Luôn chạy thử để xem transform sẽ sinh ra loại document gì. Lệnh này không ghi vào index đích:

{% code title="JSON" overflow="wrap" lineNumbers="true" %}
```json
POST _transform/tong-don-hang-theo-ngay/_preview
{
  "source": {
    "index": "don-hang"
  }
}
```
{% endcode %}

## Vòng đời: start, stop, delete

{% code title="JSON" overflow="wrap" lineNumbers="true" %}
```json
POST _transform/tong-don-hang-theo-ngay/_start
POST _transform/tong-don-hang-theo-ngay/_stop?force=true&timeout=30s
GET  _transform/tong-don-hang-theo-ngay/_stats
DELETE _transform/tong-don-hang-theo-ngay
```
{% endcode %}

`_stats` trả về số document đã xử lý, số lần lỗi và thời điểm chạy gần nhất — đây là nơi đầu tiên cần xem khi báo cáo không cập nhật.

## Xử lý sự cố thường gặp

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| Index đích trống | Transform chưa `_start`, hoặc `sync.time.field` sai kiểu | Chạy `_stats`, kiểm tra mapping của trường thời gian |
| Báo cáo thiếu bản ghi mới | `delay` nhỏ hơn độ trễ thực tế của nguồn | Tăng `sync.time.delay` |
| Lỗi `resource_already_exists_exception` | Index đích đã tồn tại với mapping khác | Xoá index đích hoặc đổi tên, rồi tạo lại transform |
| Transform dừng sau khi restart cluster | Transform ở trạng thái `stopped` | Bật lại bằng `_start` hoặc cấu hình `start` khi tạo |

{% hint style="info" %}
Nếu dữ liệu nguồn đã bị xoá nhưng index đích vẫn còn bản ghi cũ, transform không tự xoá chúng. Với `pivot`, cần xoá và tạo lại index đích khi muốn tính lại từ đầu.
{% endhint %}

## Liên quan

* [Tìm hiểu sâu về API \_reindex trong Elasticsearch](_reindex/tim-hieu-sau-ve-api-_reindex-trong-elasticsearch.md) — khi chỉ cần chép document, không cần tổng hợp.
* [Hướng dẫn di chuyển dữ liệu trong Elasticsearch sử dụng API \_reindex](_reindex/huong-dan-di-chuyen-du-lieu-trong-elasticsearch-su-dung-api-_reindex.md)

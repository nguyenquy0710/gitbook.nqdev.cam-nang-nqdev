---
description: >-
  Dùng PowerShell group kết nối TCP Established theo RemoteAddress và PID kèm
  tên process để audit kết nối tới port cụ thể trên Windows.
---

# PowerShell — Group kết nối TCP theo IP + PID (kèm tên process)

Bài viết này trong **Cẩm nang NQDEV** sẽ giúp bạn:

* Group các kết nối TCP **Established** theo **RemoteAddress + PID** kèm tên process
* Tổng hợp số lượng kết nối theo IP hoặc theo PID
* Xuất danh sách kết nối ra **CSV** để audit / đối chiếu
* Hiểu ghi chú quan trọng về **PID** (tái sử dụng PID, `OwningProcess = 4`)

👉 Các lệnh dưới đây chạy trong **PowerShell** (mở bằng **Run as Administrator** để thấy `ProcessName` / `Path` đầy đủ của process thuộc user khác). Ví dụ tổng hợp kết nối tới port **5672 / 5673** (AMQP) — thay port tuỳ theo dịch vụ bạn cần audit.

👉 Tham khảo thêm tại: [**Cẩm nang NQDEV**](https://blogs.nhquydev.net/) để cập nhật các hướng dẫn thực tế khác trên **NQDEV Platform**.

***

### 1. Group theo RemoteAddress + PID + ProcessName

Cách nhanh nhất: group trực tiếp theo các trường cần xem, đếm số kết nối mỗi nhóm rồi sắp xếp giảm dần.

{% code title="Group theo RemoteAddress + RemotePort + OwningProcess" overflow="wrap" lineNumbers="true" %}
```powershell
Get-NetTCPConnection -State Established |
    Where-Object { $_.RemotePort -in 5672, 5673 } |
    Select-Object RemoteAddress, RemotePort, OwningProcess,
                  @{N='Process';E={ (Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue).ProcessName }} |
    Group-Object RemoteAddress, RemotePort, OwningProcess, Process |
    Sort-Object Count -Descending |
    Select-Object Count, Name |
    Format-Table -AutoSize
```
{% endcode %}

Output dạng:

{% code title="Output mẫu" overflow="wrap" %}
```text
Count Name
----- ----
   42 10.0.1.15, 5672, 1234, myapp
   17 10.0.2.8, 5673, 5678, worker
    3 10.0.3.22, 5672, 1234, myapp
```
{% endcode %}

👉 Nhìn là biết ngay IP nào có nhiều kết nối nhất và process nào đang giữ chúng.

***

### 2. Dạng bảng rõ ràng hơn (không bị gộp thành string)

Khi `Group-Object` nhiều thuộc tính, trường `Name` bị gộp thành một chuỗi. Cách dưới đây tách lại thành từng cột riêng để đọc và lọc dễ hơn.

{% code title="Tách Name thành các cột riêng" overflow="wrap" lineNumbers="true" %}
```powershell
Get-NetTCPConnection -State Established |
    Where-Object { $_.RemotePort -in 5672, 5673 } |
    Group-Object RemoteAddress, RemotePort, OwningProcess |
    ForEach-Object {
        $parts = $_.Name -split ', '
        [PSCustomObject]@{
            Count       = $_.Count
            RemoteIP    = $parts[0]
            RemotePort  = [int]$parts[1]
            PID         = [int]$parts[2]
            Process     = (Get-Process -Id $parts[2] -ErrorAction SilentlyContinue).ProcessName
        }
    } |
    Sort-Object Count -Descending |
    Format-Table -AutoSize
```
{% endcode %}

***

### 3. Liệt kê chi tiết từng connection kèm PID + Process

Cần xem từng kết nối một (kể cả `LocalAddress` / `LocalPort`) thay vì group thì dùng:

{% code title="Chi tiết từng connection" overflow="wrap" lineNumbers="true" %}
```powershell
Get-NetTCPConnection -State Established |
    Where-Object { $_.RemotePort -in 5672, 5673 } |
    Select-Object LocalAddress, LocalPort,
                  RemoteAddress, RemotePort,
                  OwningProcess,
                  @{N='Process';E={ (Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue).ProcessName }} |
    Sort-Object OwningProcess, RemoteAddress |
    Format-Table -AutoSize
```
{% endcode %}

***

### 4. Count theo PID (tổng hợp, gộp mọi remote IP)

Muốn biết **process nào đang mở nhiều kết nối nhất** (bỏ qua IP đích): group theo `OwningProcess` rồi tra tên process.

{% code title="Tổng hợp theo PID" overflow="wrap" lineNumbers="true" %}
```powershell
Get-NetTCPConnection -State Established |
    Where-Object { $_.RemotePort -in 5672, 5673 } |
    Group-Object OwningProcess |
    Sort-Object Count -Descending |
    ForEach-Object {
        [PSCustomObject]@{
            Count   = $_.Count
            PID     = [int]$_.Name
            Process = (Get-Process -Id $_.Name -ErrorAction SilentlyContinue).ProcessName
        }
    } |
    Format-Table -AutoSize
```
{% endcode %}

***

### 5. Xuất CSV để audit / đối chiếu

Lưu toàn bộ danh sách kết nối ra file CSV để mở bằng Excel hoặc gửi người khác đối chiếu.

{% code title="Export CSV" overflow="wrap" lineNumbers="true" %}
```powershell
Get-NetTCPConnection -State Established |
    Where-Object { $_.RemotePort -in 5672, 5673 } |
    Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort,
                  OwningProcess,
                  @{N='Process';E={ (Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue).ProcessName }} |
    Export-Csv .\amqp_sessions.csv -NoTypeInformation -Encoding UTF8
```
{% endcode %}

***

### 6. Ghi chú quan trọng về PID

#### PID có thể bị tái sử dụng

PID trong `Get-NetTCPConnection` là process **hiện tại** đang giữ socket. Nếu process đã chết, PID có thể bị tái sử dụng cho process khác → luôn xem kèm `ProcessName` + `StartTime` để chắc chắn.

Muốn chắc chắn PID đó đúng là process đang chạy (không phải PID tái sử dụng), kiểm tra:

{% code title="Xác minh PID + StartTime + Path" overflow="wrap" lineNumbers="true" %}
```powershell
Get-NetTCPConnection -State Established |
    Where-Object { $_.RemotePort -in 5672, 5673 } |
    Select-Object -Unique OwningProcess |
    ForEach-Object {
        $p = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
        if ($p) {
            [PSCustomObject]@{
                PID       = $p.Id
                Process   = $p.ProcessName
                StartTime = $p.StartTime
                Path      = $p.Path
            }
        }
    } |
    Format-Table -AutoSize
```
{% endcode %}

#### OwningProcess = 4 (System)

Nếu thấy `OwningProcess = 4` (System) → thường là socket do kernel / driver giữ hộ (ví dụ: Hyper-V, WSL, Docker Desktop, VPN), cần quyền admin + công cụ như **Sysinternals TCPView** hoặc `netstat -bno` (admin) để xác định.

{% hint style="warning" %}
Cần chạy **PowerShell as Administrator** nếu muốn thấy `ProcessName` / `Path` đầy đủ cho process của user khác.
{% endhint %}

***

### Kết luận

Với vài dòng PowerShell, bạn có thể trả lời nhanh các câu hỏi thường gặp khi audit kết nối:

* **IP nào đang kết nối nhiều nhất?** → mục 1, 2
* **Process nào mở nhiều kết nối nhất?** → mục 4
* **Danh sách đầy đủ để lưu về đối chiếu?** → mục 5

👉 Kết hợp với bài [Hướng dẫn kiểm tra, bật và tắt logging tường lửa Windows](huong-dan-kiem-tra-bat-va-tat-logging-tuong-lua-windows.md) để có cả góc nhìn network-level lẫn process-level khi debug kết nối trên **NQDEV Platform**.

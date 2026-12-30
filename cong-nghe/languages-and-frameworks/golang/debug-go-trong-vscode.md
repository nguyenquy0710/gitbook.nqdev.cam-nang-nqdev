---
description: >-
  Hướng dẫn cấu hình debug Go trong VS Code bằng extension Go và Delve: launch.json, debug test, attach process trên Linux và Windows.
---

# Debug Go trong VS Code: cấu hình Delve, launch.json và attach process

Debug bằng `fmt.Println` nhanh nhưng dễ rối khi chương trình lớn. Bài này hướng dẫn cài **extension Go** và **Delve** (`dlv`) trong VS Code, đặt breakpoint, đọc biến, cấu hình `launch.json` để debug chương trình, debug test và attach vào process đang chạy. Các bước dùng được trên cả Linux và Windows; chỗ nào khác nhau sẽ ghi rõ.

{% hint style="info" %}
Bài đối chiếu với tài liệu debug của [golang/vscode-go](https://github.com/golang/vscode-go) và [go-delve/delve](https://github.com/go-delve/delve) tại thời điểm viết. Các bước chưa kiểm chứng được nằm ở mục **Phần chưa kiểm tra** cuối bài.
{% endhint %}

## Khái niệm cơ bản

* **Extension Go (`golang.go`):** extension chính thức của VS Code cho Go. Extension gọi Delve để điều khiển debug, đặt breakpoint và hiển thị biến.
* **Delve (`dlv`):** debugger dành riêng cho Go. Theo vscode-go, debug local mặc định dùng Delve qua giao thức DAP (`dlv-dap`).
* **launch.json:** file cấu hình debug nằm trong thư mục `.vscode/` của dự án. Mỗi cấu hình là một cách chạy: chạy chương trình, debug test hoặc attach.

## Chuẩn bị

### Yêu cầu

* **Go:** đã cài và `go version` chạy được. Hướng dẫn cài xem tại [Tutorial: Get started with Go](https://go.dev/doc/tutorial/getting-started). Bài [cheatsheet Go](cheatsheet-go-cho-nguoi-moi.md) có các lệnh `go` cơ bản.
* **VS Code:** bản đang dùng, cài sẵn.
* **Extension Go:** cài từ tab Extensions (`Ctrl+Shift+X`), tìm **Go** của Go Team at Google, ID `golang.go`.

### Cài Delve

Lệnh cài giống nhau trên Linux và Windows. Delve yêu cầu Go 1.16 trở lên:

{% code title="Cài Delve (Linux và Windows)" overflow="wrap" lineNumbers="true" %}
```bash
go install github.com/go-delve/delve/cmd/dlv@latest
dlv version
```
{% endcode %}

* **`go install ...@latest`:** tải và biên dịch `dlv` vào thư mục bin của Go (`GOBIN` hoặc `GOPATH/bin`).
* **`dlv version`:** kiểm tra Delve đã có trong `PATH` chưa. Nếu báo không tìm thấy lệnh, làm tiếp phần PATH bên dưới.
* **Cập nhật sau này:** trong VS Code, mở Command Palette (`Ctrl+Shift+P`) và chạy **Go: Install/Update Tools**, chọn `dlv`.

### Thêm GOPATH/bin vào PATH

Extension tìm `dlv` trong `GOPATH/bin`, `GOBIN` và `PATH` (theo vscode-go). Nếu `dlv version` báo không tìm thấy, thêm thư mục bin của Go vào `PATH` theo hệ điều hành:

{% tabs %}
{% tab title="Linux" %}
Xem đường dẫn bin của Go, thường là `~/go/bin`:

{% code title="Linux: thêm GOPATH/bin vào PATH" overflow="wrap" lineNumbers="true" %}
```bash
go env GOPATH
echo 'export PATH="$PATH:$(go env GOPATH)/bin"' >> ~/.bashrc   # shell zsh: thay ~/.bashrc bằng ~/.zshrc
source ~/.bashrc
```
{% endcode %}

* Dùng `~/.bashrc` nếu shell là bash, `~/.zshrc` nếu shell là zsh.
* Mở terminal mới hoặc chạy `source` để áp dụng. Sau đó chạy lại `dlv version`.
{% endtab %}
{% tab title="Windows (PowerShell)" %}
Xem đường dẫn bin của Go, thường là `%USERPROFILE%\go\bin`:

{% code title="Windows: thêm GOPATH\bin vào PATH của user" overflow="wrap" lineNumbers="true" %}
```powershell
go env GOPATH
$bin = Join-Path (go env GOPATH) "bin"
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")
[Environment]::SetEnvironmentVariable("Path", "$userPath;$bin", "User")
```
{% endcode %}

* Lệnh trên ghi vào biến môi trường **User**, không cần quyền admin.
* Đóng và mở lại PowerShell, VS Code sau khi đổi `PATH` để tiến trình mới nhận giá trị mới.
* Cách làm bằng giao diện: **Settings → Edit environment variables for your account → Path → New**, rồi thêm `%USERPROFILE%\go\bin`.
{% endtab %}
{% endtabs %}

{% hint style="info" %}
Nếu đã đặt `GOBIN`, `dlv` sẽ nằm trong thư mục đó thay vì `GOPATH/bin`. Chạy `go env GOBIN` để kiểm tra và thêm đúng thư mục đó vào `PATH`.
{% endhint %}

## Debug nhanh

### Đặt breakpoint và bắt đầu

Ví dụ file `main.go` dưới đây tính tổng đơn hàng:

{% code title="main.go" overflow="wrap" lineNumbers="true" %}
```go
package main

import "fmt"

type Order struct {
	ID    int
	Total float64
}

func main() {
	orders := []Order{{ID: 1, Total: 120.5}, {ID: 2, Total: 80}}
	sum := 0.0
	for _, o := range orders {
		sum += o.Total // đặt breakpoint ở dòng này
	}
	fmt.Println("Tổng:", sum)
}
```
{% endcode %}

1. Mở `main.go`, bấm vào lề trái cạnh số dòng (hoặc đặt con trỏ vào dòng rồi nhấn `F9`) để tạo chấm đỏ breakpoint.
2. Nhấn `F5`. Nếu chưa có `launch.json`, extension tự chọn cấu hình mặc định theo file đang mở.
3. Chương trình dừng tại breakpoint, dòng đang dừng được tô sáng.

{% hint style="warning" %}
`Ctrl+F5` là **Start Without Debugging**, chạy chương trình bỏ qua toàn bộ breakpoint. Khi cần dừng lại, luôn dùng `F5`.
{% endhint %}

### Bảng phím điều khiển

Các phím dưới đây giống nhau trên Linux và Windows (theo vscode-go):

| Phím | Hành động | Ghi chú |
| ----- | ----- | ----- |
| `F5` | Continue / Pause | Chạy tiếp đến breakpoint kế tiếp |
| `F10` | Step Over | Chạy dòng hiện tại, không đi vào hàm con |
| `F11` | Step Into | Đi vào bên trong hàm được gọi ở dòng hiện tại |
| `Shift+F11` | Step Out | Chạy tiếp đến khi thoát khỏi hàm hiện tại |
| `Ctrl+Shift+F5` | Restart | Thực chất là Stop rồi Start lại |
| `Shift+F5` | Stop (launch) / Disconnect (attach) | Với attach, disconnect để process tiếp tục chạy |
| `Alt+Shift+F5` | Terminate | Chỉ có với attach, kết thúc process đích |
| `F9` | Bật/tắt breakpoint | Áp dụng cho dòng con trỏ đang đứng |

### Đọc biến và biểu thức

* **VARIABLES:** giá trị biến cục bộ và tham số của stack frame đang chọn. Biến toàn cục mặc định bị ẩn, có thể bật bằng `showGlobalVariables` (xem phần launch.json).
* **WATCH:** biểu thức bạn muốn theo dõi liên tục, ví dụ `o.Total * 2`. Bấm `+` trong WATCH để thêm, hoặc chuột phải một biến trong VARIABLES chọn **Add to Watch**.
* **DEBUG CONSOLE:** nhập biểu thức theo cú pháp Delve, ví dụ `len(orders)` hoặc `o.Total`. Gọi hàm trong console là tính năng thử nghiệm, có thể gây treo khi dùng nhiều.
* **CALL STACK:** danh sách stack frame và goroutine. Chọn một frame để xem biến của frame đó.
* **BREAKPOINTS:** danh sách breakpoint. Breakpoint màu xám nghĩa là Delve chưa gắn được vào dòng đó.
* Di chuột lên biến trong editor để xem giá trị khi đang dừng.

{% hint style="info" %}
Dùng **breakpoint có điều kiện**: chuột phải vào chấm đỏ, chọn **Edit Breakpoint**, nhập biểu thức như `o.ID == 2`. Breakpoint chỉ dừng khi điều kiện đúng.
{% endhint %}

## Cấu hình launch.json

### Tạo file

Có hai cách:

* Mở **Run and Debug** (`Ctrl+Shift+D`), bấm **create a launch.json file**, chọn **Go: Launch Package**.
* Hoặc mở Command Palette, chạy **Debug: Open launch.json**, rồi bấm **Add Configuration** để chèn cấu hình mẫu.

File được tạo tại `.vscode/launch.json`. Với dự án nhiều thư mục, đặt file ở thư mục gốc workspace.

### Cấu hình mẫu

Ba cấu hình dưới đây dùng được trên cả Linux và Windows: chạy chương trình (`auto`), debug test (`test`) và attach (`local`).

{% code title=".vscode/launch.json" overflow="wrap" lineNumbers="true" %}
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Go: Chạy package (auto)",
      "type": "go",
      "request": "launch",
      "mode": "auto",
      "program": "${workspaceFolder}",
      "args": ["--port", "8080"],
      "env": {
        "APP_ENV": "development"
      }
    },
    {
      "name": "Go: Debug test (file đang mở)",
      "type": "go",
      "request": "launch",
      "mode": "test",
      "program": "${fileDirname}"
    },
    {
      "name": "Go: Attach vào process đang chạy",
      "type": "go",
      "request": "attach",
      "mode": "local",
      "processId": 0
    }
  ]
}
```
{% endcode %}

### Cấu hình chạy chương trình (mode auto)

* **`"mode": "auto"`:** extension tự chọn `debug` hoặc `test` tùy file đang mở. Mở file `main.go` thì chạy như chương trình, mở file `*_test.go` thì chạy như test.
* **`"program": "${workspaceFolder}"`:** đường dẫn tới thư mục chứa package `main`, hoặc tới file Go. VS Code thay `${workspaceFolder}` bằng đường dẫn tuyệt đối của workspace, nên cùng cấu hình chạy được trên Linux và Windows.
* **Khi kết thúc phiên debug:** chương trình được dừng cùng với phiên debug.

Các thuộc tính thường dùng:

| Thuộc tính | Ý nghĩa |
| ----- | ----- |
| `args` | Tham số dòng lệnh truyền vào chương trình, dạng mảng chuỗi. Mặc định là `[]` |
| `env` | Biến môi trường truyền cho chương trình, dạng `"KEY": "value"`. Ưu tiên cao nhất khi trùng với `envFile` |
| `envFile` | Đường dẫn tới file `.env` dạng `KEY=value`, ví dụ `${workspaceFolder}/.env`. Dùng được cho cả Linux và Windows |
| `cwd` | Thư mục làm việc của chương trình. Nếu bỏ trống, dùng thư mục chứa `program` |
| `buildFlags` | Cờ truyền cho trình biên dịch Go khi Delve build, ví dụ `-tags` |
| `stopOnEntry` | `true` thì dừng ngay ở dòng đầu, tiện để kiểm tra breakpoint có được gắn đúng không |
| `console` | `integratedTerminal` để chương trình đọc được `stdin` trong terminal VS Code |

{% hint style="info" %}
Chương trình đọc input từ bàn phím (`bufio.Scanner` trên `os.Stdin`) sẽ bị treo nếu dùng console mặc định. Đặt `"console": "integratedTerminal"` để nhập được trong terminal.
{% endhint %}

{% hint style="warning" %}
Trong JSON, đường dẫn Windows phải viết `\\`, ví dụ `"C:\\code\\app"`. Dùng `${workspaceFolder}` để tránh lỗi escape và không phải sửa khi đổi máy.
{% endhint %}

### Debug test (mode test)

Cấu hình `"mode": "test"` build và chạy test trong package, có breakpoint trong code được test. Với mẫu trên, mở một file `*_test.go` rồi nhấn `F5` (hoặc chọn cấu hình **Go: Debug test (file đang mở)**):

{% code title="calc_test.go" overflow="wrap" lineNumbers="true" %}
```go
package calc

import "testing"

func TestTinhTong(t *testing.T) {
	got := Tong(2, 3) // đặt breakpoint ở đây rồi F11 để đi vào Tong
	if got != 5 {
		t.Fatalf("muốn 5, được %d", got)
	}
}
```
{% endcode %}

* **`"program": "${fileDirname}"`:** thư mục chứa file test đang mở, tức là package cần debug.
* Chạy một test cụ thể: bấm **debug test** trên dòng `func TestXxx` (CodeLens) hoặc qua Test Explorer. Lưu ý các cách này **không dùng** cấu hình `launch.json`, mà dùng `go.testFlags` và `go.delveConfig` trong settings (theo vscode-go).

{% hint style="info" %}
Muốn debug cùng một cấu hình cho mọi lần chạy test, đặt cấu hình `mode: test` trong `launch.json` và chọn nó từ danh sách trong Run and Debug.
{% endhint %}

### Attach vào process đang chạy (mode local)

Dùng khi chương trình đã chạy sẵn (ví dụ service đang chạy trong terminal) và cần gắn debugger vào. Chương trình phải build với cờ tắt tối ưu (`-N` tắt optimization, `-l` tắt inlining), nếu không breakpoint sẽ không chính xác:

{% code title="Build để attach được" overflow="wrap" lineNumbers="true" %}
```bash
go build -gcflags='all=-N -l' -o app .
```
{% endcode %}

* Đặt cờ trong dấu nháy đơn để shell không tách chuỗi có khoảng trắng bên trong.
* Trên PowerShell, cách truyền cờ có khoảng trắng có thể khác. Xem mục **Phần chưa kiểm tra**.

Cấu hình attach (`"processId": 0`) sẽ hiện danh sách process để chọn khi bắt đầu phiên debug. Ngoài ra có thể điền thẳng:

* **Số PID:** `"processId": 12345`.
* **Tên chương trình:** `"processId": "app"`. Nếu trùng nhiều process, extension hiện danh sách để chọn.

Khi kết thúc phiên attach:

* **Disconnect (`Shift+F5`):** ngắt kết nối. Process đích tiếp tục chạy.
* **Stop:** dừng cả Delve lẫn process đích.

#### Attach trên Linux

{% hint style="warning" %}
Trên Linux, kernel có tham số `ptrace_scope` (module Yama) quy định tiến trình nào được phép gắn debugger vào tiến trình khác. Nếu giá trị đang chặt, attach có thể bị từ chối. Xem giá trị hiện tại bằng `cat /proc/sys/kernel/yama/ptrace_scope`. Chỉ đổi giá trị khi hiểu rủi ro bảo mật, và chỉ trên máy dev của bạn. Chi tiết xem mục **Phần chưa kiểm tra**.
{% endhint %}

#### Attach trên Windows

* Bài chưa kiểm chứng các yêu cầu riêng khi attach trên Windows. Nếu `dlv.exe` bị chặn, kiểm tra antivirus / Windows Security. Chi tiết xem mục **Phần chưa kiểm tra**.

#### Attach bằng dòng lệnh

Khi không muốn dùng VS Code, Delve cũng attach được từ terminal:

{% code title="Attach bằng dlv" overflow="wrap" lineNumbers="true" %}
```bash
dlv attach <PID>
```
{% endcode %}

Thay `<PID>` bằng số process của chương trình (lấy bằng lệnh liệt kê process của hệ điều hành).

## Lỗi thường gặp

| Lỗi / triệu chứng | Nguyên nhân | Cách xử lý |
| ----- | ----- | ----- |
| Breakpoint màu xám, không dừng | Delve không gắn được vào dòng đó, hoặc dòng không có code chạy được (dòng trống, comment) | Đặt lại breakpoint trên dòng có lệnh. Bật `stopOnEntry: true` để xem trong BREAKPOINTS breakpoint có được gắn không |
| Chạy bằng `Ctrl+F5` nhưng không dừng | `Ctrl+F5` là Start Without Debugging, bỏ qua breakpoint | Dùng `F5` |
| Breakpoint không dừng dù đã `F5` | Đường dẫn file VS Code gửi không khớp với đường dẫn trong binary, thường do `-trimpath` hoặc symlink | Bỏ `-trimpath` trong `buildFlags` và `GOFLAGS` nếu không cần. Hoặc cấu hình `substitutePath` |
| `could not find file` khi đặt breakpoint | Cùng nguyên nhân trên, hoặc workspace nằm sau symlink | Mở đường dẫn thật (không phải symlink) của dự án trong VS Code |
| `decoding dwarf section info` hoặc `could not open debug info` | Binary bị strip bằng `-ldflags '-s -w'`, hoặc attach vào binary build bằng `go run` | Bỏ `-s -w` khỏi `buildFlags`. Để Delve tự build, hoặc build bằng `go build -gcflags=all="-N -l"` |
| Debug test từ CodeLens không đọc `launch.json` | Đây là thiết kế của extension, không phải lỗi cấu hình | Đặt cờ test trong `go.testFlags`, cấu hình Delve trong `go.delveConfig` (settings), hoặc chạy cấu hình `mode: test` từ `launch.json` |
| Extension báo thiếu hoặc cũ `dlv` | `dlv` chưa có trong `PATH`, hoặc bản cũ không hỗ trợ DAP | Chạy **Go: Install/Update Tools**. Nếu dùng bản tự cài, trỏ đường dẫn bằng `go.alternateTools` |
| Chương trình treo khi đọc input | Console mặc định không cấp `stdin` cho chương trình | Đặt `"console": "integratedTerminal"` trong `launch.json` |
| `Unable to retrieve goroutines: input/output error` trong container | Container chạy bằng emulation (ví dụ `linux/amd64` trên máy Apple Silicon) | Dùng image đúng kiến trúc của máy. Delve không hỗ trợ debug chương trình chạy giả lập |
| Đường dẫn Windows làm `launch.json` lỗi | Dấu `\` không được escape trong JSON | Viết `\\` hoặc dùng `${workspaceFolder}` |
| `dlv version` không tìm thấy lệnh (cả hai hệ điều hành) | `GOPATH/bin` chưa có trong `PATH` | Làm lại phần thêm `GOPATH/bin` vào `PATH` ở trên, rồi mở terminal mới |

## Phần chưa kiểm tra

Các mục dưới đây chưa đối chiếu được với tài liệu chính thức trong khi viết bài, hoặc chưa thử trên máy thật:

* **`ptrace_scope` trên Linux:** tham số Yama và các giá trị 0, 1, 2, 3 chưa thấy trong tài liệu Delve đã đọc. Lệnh kiểm tra `cat /proc/sys/kernel/yama/ptrace_scope` và cách đổi giá trị chưa chạy thử trên máy thật. Đổi giá trị ảnh hưởng bảo mật của toàn hệ thống, không nên làm trên máy dùng chung.
* **Windows Defender / antivirus chặn `dlv.exe`:** tài liệu Delve và vscode-go đã đọc không nhắc đến vấn đề này. Cách kiểm tra trong **Windows Security → Protection history** và cách thêm ngoại lệ chưa thử.
* **Đường dẫn mặc định `GOPATH`:** bài ghi `~/go` và `%USERPROFILE%\go` theo mặc định của Go, chưa kiểm tra trên máy Linux và Windows cụ thể.
* **Lệnh PowerShell thêm PATH:** chưa chạy thử trên Windows. Đổi `PATH` ở phạm vi User có thể ảnh hưởng đến các chương trình khác, nên đọc kỹ trước khi chạy.
* **Truyền `-gcflags` trên PowerShell:** chuỗi có khoảng trắng bên trong có thể bị tách khi truyền cho lệnh `go` trên một số phiên bản PowerShell. Chưa thử trên máy Windows. Nếu lỗi, thử đổi cách quote hoặc dùng cmd.
* **Lệnh tìm PID để attach** (liệt kê process trên Linux và Windows): chưa đối chiếu với tài liệu Delve.
* **Đầu ra của `dlv version`:** bài không mô tả chi tiết chuỗi hiển thị, chỉ dùng lệnh để kiểm tra có chạy được không.
* **Extension ID `golang.go` và publisher "Go Team at Google":** lấy theo thông tin đã biết, chưa kiểm tra trên VS Code Marketplace trong khi viết.
* **Tên lệnh trong Command Palette** (`Debug: Open launch.json`, `Go: Launch Package`, `Go: Install/Update Tools`): tên lệnh `Go: Install/Update Tools` và `Go: Launch Package` đối chiếu được với tài liệu vscode-go. `Debug: Open launch.json` chưa đối chiếu, có thể khác trên phiên bản VS Code đang dùng.
* **Phiên bản cụ thể:** bài không ghi số phiên bản Go, Delve hay VS Code. Kiểm tra bản đang dùng trước khi làm theo.
* **Remote debugging và Dev Container:** bài chỉ nhắc ngắn ở phần lỗi, không hướng dẫn chi tiết.

## Tài liệu tham khảo

* [golang/vscode-go](https://github.com/golang/vscode-go) — extension Go cho VS Code, tài liệu debug tại [docs/debugging.md](https://github.com/golang/vscode-go/blob/master/docs/debugging.md)
* [go-delve/delve](https://github.com/go-delve/delve) — debugger Go, [hướng dẫn cài đặt](https://github.com/go-delve/delve/blob/master/Documentation/installation/README.md) và [FAQ](https://github.com/go-delve/delve/blob/master/Documentation/faq.md)
* [Tutorial: Get started with Go](https://go.dev/doc/tutorial/getting-started)

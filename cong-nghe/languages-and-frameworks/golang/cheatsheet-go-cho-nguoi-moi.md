---
description: >-
  Cheatsheet cú pháp Go cho người mới: lệnh go, biến, kiểu dữ liệu, struct, interface,
  xử lý lỗi, goroutine và channel kèm ví dụ và bảng lỗi thường gặp.
---

# Cheatsheet cú pháp Go cho người mới

Go (Golang) có cú pháp ngắn, ít khái niệm và được biên dịch thành file thực thi. Bài này tóm tắt những thứ bạn cần dùng hằng ngày: lệnh `go`, biến, kiểu dữ liệu, cấu trúc điều khiển, hàm, struct, interface, xử lý lỗi và concurrency.

{% hint style="info" %}
Các ví dụ được lấy theo cú pháp trong [Go Tutorial: Get started](https://go.dev/doc/tutorial/getting-started), [Effective Go](https://go.dev/doc/effective_go) và [Go Language Specification](https://go.dev/ref/spec). Phần chưa đối chiếu được xem ở mục cuối bài.
{% endhint %}

## Cài đặt và lệnh go cơ bản

Cài Go theo hướng dẫn trên [trang tải chính thức](https://go.dev/doc/tutorial/getting-started) (mục *Install Go*). Sau khi cài, các lệnh `go` dùng chung:

{% code title="Các lệnh go thường dùng" overflow="wrap" lineNumbers="true" %}
```bash
go mod init example/hello   # tạo go.mod, khai báo module path (đặt một lần cho mỗi dự án)
go run .                    # biên dịch và chạy package main trong thư mục hiện tại
go build                    # biên dịch ra file thực thi
go fmt ./...                # format toàn bộ code theo chuẩn gofmt
go mod tidy                 # thêm dependency còn thiếu, bỏ dependency không dùng, cập nhật go.sum
go help                     # danh sách tất cả lệnh go
```
{% endcode %}

* **`go.mod`:** file theo dõi module và dependency. Nằm cùng code, nên commit vào repository.
* **`go mod init`:** chỉ chạy một lần khi tạo dự án. Module path thường là địa chỉ repo, ví dụ `github.com/ten-ban/ten-app`.
* **`go fmt`:** Go không tranh luận về định dạng. Chạy `go fmt` là code đúng style chung của cộng đồng (tương đương `gofmt`).

## Chương trình Hello World

{% code title="main.go" overflow="wrap" lineNumbers="true" %}
```go
package main

import "fmt"

func main() {
	fmt.Println("Hello, World!")
}
```
{% endcode %}

* **`package main`:** package có tên `main` là chương trình chạy được.
* **`import "fmt"`:** import package `fmt` trong thư viện chuẩn để in chữ ra màn hình.
* **`func main()`:** hàm chạy đầu tiên khi chương trình khởi động.

Chạy: `go run .`

## Biến và hằng

{% code title="Khai báo biến và hằng" overflow="wrap" lineNumbers="true" %}
```go
package main

import "fmt"

const Version = "1.0" // hằng số, giá trị cố định lúc biên dịch

func main() {
	var name string = "Gopher" // khai báo tường minh kiểu
	var age int                // không gán giá trị → nhận zero value là 0
	city := "Hà Nội"           // := khai báo và gán, Go tự suy luận kiểu string

	age, city = 20, "Đà Nẵng"  // gán nhiều biến cùng lúc
	fmt.Println(name, age, city, Version)
}
```
{% endcode %}

* **`var`:** khai báo biến, có thể kèm kiểu và giá trị khởi tạo.
* **`:=`:** khai báo ngắn gọn bên trong hàm. Chỉ dùng được khi có ít nhất một biến mới ở bên trái.
* **`const`:** khai báo hằng số.
* **Zero value:** biến chưa gán giá trị nhận giá trị mặc định: `false` cho bool, `0` cho số, `""` cho string, `nil` cho con trỏ, slice, map, channel, function và interface (theo [Go Spec](https://go.dev/ref/spec)).

## Kiểu dữ liệu cơ bản

{% code title="Các kiểu dữ liệu cơ bản" overflow="wrap" lineNumbers="true" %}
```go
var b bool = true           // bool: true / false
var s string = "xin chào"   // string: chuỗi, bất biến
var i int = 42              // int: số nguyên có dấu
var u8 uint8 = 255          // uint8 (alias là byte): số nguyên không dấu 8 bit
var f float64 = 3.14        // float64: số thực
var r rune = 'A'            // rune: một ký tự Unicode (code point)

var x float64 = float64(i)  // Go không tự ép kiểu, phải chuyển kiểu tường minh
```
{% endcode %}

* **`string` và `rune`:** `"..."` là chuỗi, `'A'` là rune (một ký tự). Hai kiểu khác nhau, không gán lẫn cho nhau.
* **Không ép kiểu ngầm:** `int` và `float64` không cộng trực tiếp được. Phải viết `float64(i)`.

## if

{% code title="if / else if / else" overflow="wrap" lineNumbers="true" %}
```go
score := 7

if score >= 8 {
	fmt.Println("Giỏi")
} else if score >= 5 {
	fmt.Println("Đạt")
} else {
	fmt.Println("Chưa đạt")
}

// if kèm câu lệnh khởi tạo: biến n chỉ tồn tại trong khối if
if n := len(os.Args); n > 1 {
	fmt.Println("Có tham số:", os.Args[1])
}
```
{% endcode %}

* **Không có ngoặc tròn** quanh điều kiện, nhưng **dấu `{` bắt buộc** nằm cùng dòng với `if`.
* Mẫu thường gặp trong Go: `if err := f(); err != nil { ... }`.

## for (không có while)

Go chỉ có **một** từ khóa lặp là `for`. Dùng `for` để thay cho `while` và `do-while`.

{% code title="Các dạng của for" overflow="wrap" lineNumbers="true" %}
```go
// 1. giống for của C
for i := 0; i < 5; i++ {
	fmt.Println(i)
}

// 2. giống while
n := 1
for n < 100 {
	n *= 2
}

// 3. vòng lặp vô hạn, thoát bằng break
for {
	break
}

// 4. range: duyệt slice, array, map, string, channel
nums := []int{10, 20, 30}
for i, v := range nums {
	fmt.Println(i, v) // index và giá trị
}
for _, v := range nums {
	fmt.Println(v) // dấu _ bỏ qua index
}
```
{% endcode %}

## switch

{% code title="switch có biểu thức và không biểu thức" overflow="wrap" lineNumbers="true" %}
```go
day := "Thứ 7"

switch day {
case "Thứ 7", "Chủ nhật": // nhiều giá trị trong một case
	fmt.Println("Nghỉ")
case "Thứ 2":
	fmt.Println("Đầu tuần")
default:
	fmt.Println("Ngày làm việc")
}

// switch không có biểu thức: thay thế chuỗi if / else if
score := 9
switch {
case score >= 8:
	fmt.Println("A")
default:
	fmt.Println("B")
}
```
{% endcode %}

* Mỗi `case` **tự dừng** sau khi chạy, không rơi xuống `case` kế tiếp. Muốn rơi xuống thì dùng từ khóa `fallthrough` tường minh.

## Hàm và nhiều giá trị trả về

{% code title="Hàm trả về nhiều giá trị" overflow="wrap" lineNumbers="true" %}
```go
package main

import (
	"errors"
	"fmt"
)

func add(a, b int) int {
	return a + b
}

// trả về kết quả và error, đây là kiểu thường gặp nhất trong Go
func divide(a, b float64) (float64, error) {
	if b == 0 {
		return 0, errors.New("không thể chia cho 0")
	}
	return a / b, nil
}

func main() {
	fmt.Println(add(2, 3))

	result, err := divide(10, 2)
	if err != nil {
		fmt.Println("Lỗi:", err)
		return
	}
	fmt.Println(result) // 5
}
```
{% endcode %}

* Kiểu tham số ghi sau tên biến: `a, b int` nghĩa là cả `a` và `b` đều là `int`.
* Hàm có thể trả về nhiều giá trị, phổ biến nhất là `(kết quả, error)`.

## Mảng, slice và map

{% code title="array, slice và map" overflow="wrap" lineNumbers="true" %}
```go
// array: độ dài cố định, độ dài là một phần của kiểu
arr := [3]int{1, 2, 3}

// slice: độ dài linh hoạt, dùng nhiều nhất trong thực tế
nums := []int{1, 2, 3}
nums = append(nums, 4)  // append trả về slice mới, phải gán lại
sub := nums[1:3]        // cắt slice: [2 3]

// map: cặp khóa - giá trị
ages := make(map[string]int)
ages["An"] = 20
ages["Bình"] = 25

if v, ok := ages["Cường"]; ok {
	fmt.Println("Tuổi:", v)
} else {
	fmt.Println("Không có Cường")
}

delete(ages, "An")
```
{% endcode %}

* **`make`:** dùng để tạo map (`make(map[string]int)`) và slice (`make([]int, 0, 10)`). Map chưa `make` là `nil`, ghi vào sẽ panic.
* **`ok` trong map:** dùng để phân biệt "không có khóa" với "giá trị zero value".

## Struct và method

{% code title="struct với method" overflow="wrap" lineNumbers="true" %}
```go
type User struct {
	Name string
	Age  int
}

// value receiver: nhận bản sao, chỉ dùng để đọc
func (u User) Greet() string {
	return "Xin chào, " + u.Name
}

// pointer receiver: sửa được dữ liệu của chính struct
func (u *User) Birthday() {
	u.Age++
}

func main() {
	u := User{Name: "An", Age: 20}
	u.Birthday()
	fmt.Println(u.Greet(), u.Age) // Xin chào, An 21
}
```
{% endcode %}

* **Tên viết hoa** (`Name`, `Greet`) là exported, dùng được ngoài package. Tên viết thường là nội bộ package.
* Theo [Effective Go](https://go.dev/doc/effective_go), getter không cần tiền tố `Get`: field `owner` thì method gọi là `Owner()`.

## Con trỏ

{% code title="Con trỏ" overflow="wrap" lineNumbers="true" %}
```go
x := 10
p := &x   // & lấy địa chỉ của x, p có kiểu *int
*p = 20   // * đọc hoặc ghi giá trị qua con trỏ
fmt.Println(x) // 20
```
{% endcode %}

* Go **không có phép tính số học trên con trỏ** như C.
* Dùng con trỏ khi cần sửa giá trị gốc hoặc tránh copy struct lớn. Con trỏ có thể là `nil`, dereference `nil` gây panic.

## Interface

{% code title="Interface được thỏa mãn ngầm" overflow="wrap" lineNumbers="true" %}
```go
type Speaker interface {
	Speak() string
}

type Dog struct{}

func (d Dog) Speak() string {
	return "Gâu"
}

func main() {
	var s Speaker = Dog{} // Dog có method Speak nên thỏa Speaker, không cần khai báo "implements"
	fmt.Println(s.Speak())
}
```
{% endcode %}

* Interface chỉ liệt kê method. Kiểu nào có đủ method đó là tự động thỏa interface.
* Theo Effective Go, interface một method thường đặt tên theo method + hậu tố `-er` (ví dụ `Reader`, `Writer`).
* `error` cũng là một interface: `type error interface { Error() string }`.

## Xử lý lỗi: error và defer

Go không có `try/catch`. Lỗi là một giá trị trả về và được kiểm tra ngay sau khi gọi hàm.

{% code title="error và defer" overflow="wrap" lineNumbers="true" %}
```go
package main

import (
	"fmt"
	"os"
)

func readFile(name string) error {
	f, err := os.Open(name)
	if err != nil {
		return err // trả lỗi cho người gọi, không bỏ qua
	}
	defer f.Close() // chạy khi readFile kết thúc, kể cả khi return sớm

	fmt.Println("Đã mở:", f.Name())
	return nil
}

func main() {
	if err := readFile("khong-ton-tai.txt"); err != nil {
		fmt.Println("Lỗi:", err)
	}
}
```
{% endcode %}

* **`defer`:** lên lịch một lệnh chạy khi hàm hiện tại kết thúc. Thường dùng để đóng file, unlock mutex.
* **`panic`:** dừng chương trình khi gặp lỗi không thể tiếp tục. Theo Effective Go, thư viện không nên panic vì người gọi không kiểm soát được. Dùng `recover` trong `defer` khi cần bắt panic.

## Goroutine và channel

* **Goroutine:** hàm chạy đồng thời, tạo bằng từ khóa `go`.
* **Channel:** kênh truyền dữ liệu giữa các goroutine, tạo bằng `make(chan kiểu)`.

{% code title="Goroutine và channel" overflow="wrap" lineNumbers="true" %}
```go
package main

import "fmt"

func main() {
	ch := make(chan string) // unbuffered: gửi và nhận phải gặp nhau

	go func() {
		ch <- "xong việc" // gửi: chờ đến khi có người nhận
	}()

	msg := <-ch // nhận: chờ đến khi có dữ liệu
	fmt.Println(msg)
}
```
{% endcode %}

* **Buffered channel:** `make(chan int, 100)` cho phép gửi trước tối đa 100 giá trị mà không chờ.
* **`main` không chờ goroutine:** khi `main` return, chương trình thoát. Dùng channel hoặc `sync.WaitGroup` để chờ.
* Theo Go Tutorial, triết lý của Go: *"Don't communicate by sharing memory, share memory by communicating."*

## Bảng lỗi thường gặp của người mới

| Lỗi / triệu chứng | Nguyên nhân | Cách xử lý |
| ----- | ----- | ----- |
| `declared and not used` | Khai báo biến nhưng không dùng | Dùng biến đó, hoặc gán cho `_`, hoặc xóa khai báo |
| Import không dùng | Import package thừa | Xóa dòng import (`go fmt` và IDE thường tự xử lý) |
| `no new variables on left side of :=` | Dùng `:=` mà không có biến mới bên trái | Dùng `=` để gán lại biến đã có |
| Lỗi cú pháp quanh dấu `{` | Đặt `{` của `if`, `for`, `switch` xuống dòng mới | Giữ `{` cùng dòng với lệnh (Go tự chèn dấu `;` ở cuối dòng) |
| Không biên dịch khi cộng `int` với `float64` | Go không ép kiểu ngầm | Chuyển kiểu tường minh, ví dụ `float64(i)` |
| Dùng `while` không chạy | Go không có `while` | Dùng `for condition { }` |
| `append` không đổi slice | Quên gán lại kết quả | Viết `s = append(s, x)` |
| Panic khi ghi map | Map chưa `make`, đang là `nil` | Khởi tạo bằng `make(map[...]...)` |
| Panic nil pointer | Dereference con trỏ `nil` | Kiểm tra `p != nil` trước khi dùng |
| Chương trình thoát, goroutine không chạy hết | `main` return trước goroutine | Chờ bằng channel hoặc `sync.WaitGroup` |
| `deadlock!` | Gửi hoặc nhận channel không có bên đối diện | Đảm bảo có goroutine nhận/gửi, hoặc dùng buffered channel |
| Biến `x` không xuất hiện ngoài package | Tên viết thường là unexported | Viết hoa chữ đầu nếu cần dùng từ package khác |
| `go run` báo không tìm thấy module | Thiếu `go.mod` | Chạy `go mod init <module-path>` ở thư mục gốc dự án |

## Lộ trình học gợi ý

1. **Cài đặt và Hello World:** làm theo [Get started with Go](https://go.dev/doc/tutorial/getting-started), chạy được `go mod init`, `go run .`, `go mod tidy`.
2. **Cú pháp cơ bản:** học [A Tour of Go](https://go.dev/tour/basics/1) — biến, kiểu, vòng lặp, hàm, struct.
3. **Viết idiomatic:** đọc [Effective Go](https://go.dev/doc/effective_go) để nắm quy ước đặt tên, xử lý lỗi và goroutine.
4. **Tra cứu chi tiết:** khi cần đúng quy tắc ngôn ngữ, đọc [Go Language Specification](https://go.dev/ref/spec).
5. **Thực hành:** viết một CLI nhỏ (đọc file, đếm từ, gọi API). Tìm package trên [pkg.go.dev](https://pkg.go.dev) như tutorial hướng dẫn.
6. **Concurrency:** quay lại goroutine và channel sau khi đã viết vài chương trình tuần tự, rồi làm bài tập nhỏ về worker pool.

{% hint style="warning" %}
**Effective Go** ghi rõ trang này được viết cho bản Go năm 2009 và **chưa cập nhật cho generics, modules và các thư viện mới**. Dùng nó để học phong cách viết code, còn quy tắc hiện hành xem ở Go Spec và tài liệu modules.
{% endhint %}

## Phần chưa đối chiếu với go.dev

Các phần sau chưa kiểm chứng trực tiếp với tài liệu chính thức trong khi viết bài:

* **Tour of Go (`/tour/basics/1`):** trang chỉ trả về khung giao diện, nội dung bài học không đọc được. Các ví dụ về biến và kiểu trong bài cần kiểm tra lại trên trang này.
* **Go Language Specification:** đã đọc phần đầu (từ vựng, keyword, zero value, init, error, panic). Phần kiểu chi tiết, statement, quy tắc `defer` nhiều lệnh, và quy tắc `:=` ở package level chưa đối chiếu đầy đủ.
* **Lệnh `go build`, `go help`:** chưa đối chiếu mô tả trong tài liệu lệnh `go`. Chi tiết tham số có thể khác theo phiên bản Go.
* **Phiên bản Go:** bài không ghi số phiên bản cụ thể. Trước khi học, kiểm tra bản Go đang cài theo [trang tải chính thức](https://go.dev/doc/tutorial/getting-started).

## Tài liệu tham khảo

* [Tutorial: Get started with Go](https://go.dev/doc/tutorial/getting-started)
* [Effective Go](https://go.dev/doc/effective_go)
* [A Tour of Go](https://go.dev/tour/basics/1)
* [The Go Programming Language Specification](https://go.dev/ref/spec)
* [pkg.go.dev](https://pkg.go.dev)

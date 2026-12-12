---
description: >-
  .NET 11 ra mắt 10/11/2026: C# 15 union types, Native AOT CLI host, CoreCLR cho
  MAUI, OpenAPI 3.2, breaking change decimal và checklist nâng cấp.
---

# .NET 11: Có gì mới và những điểm cần lưu ý khi nâng cấp

Microsoft phát hành **.NET 11** ngày **10/11/2026** tại .NET Conf 2026, kèm SDK 11.0.100 và runtime 11.0.0. Đây là bản **STS** (Standard Term Support) hai năm, không phải LTS. Bài viết tổng hợp những thay đổi đáng chú ý nhất theo từng mảng — ngôn ngữ, SDK, runtime, thư viện, web, desktop — và những chỗ dễ làm hỏng ứng dụng đang chạy khi nâng cấp.

## Vòng đời hỗ trợ: .NET 11 là STS, không phải LTS

Đây là điểm dễ hiểu sai nhất. .NET 11 không kế thừa vị thế LTS của .NET 10; hai bản **cùng hạn hỗ trợ** nhưng khác loại phát hành.

| Phiên bản | Loại | Phát hành | Hết hỗ trợ |
| --- | --- | --- | --- |
| .NET 8 | LTS | 14/11/2023 | 10/11/2026 — đã hết |
| .NET 9 | STS | 12/11/2024 | 10/11/2026 — đã hết |
| .NET 10 | LTS | 11/11/2025 | 14/11/2028 |
| .NET 11 | STS | 10/11/2026 | 14/11/2028 |
| .NET MAUI 11 | theo policy riêng | 10/11/2026 | 09/05/2028 |

* **.NET 8 và .NET 9 hết hỗ trợ đúng ngày .NET 11 ra mắt:** ứng dụng vẫn chạy nhưng không còn bản vá bảo mật hay hỗ trợ kỹ thuật.
* **STS và LTS có cùng chất lượng và chính sách servicing**, chỉ khác độ dài hỗ trợ — nên chọn .NET 11 nếu cần tính năng mới, chọn .NET 10 nếu cần vòng đời LTS.
* **.NET MAUI có đồng hồ riêng:** MAUI 11 hết hỗ trợ 09/05/2028 (18 tháng), ngắn hơn phần còn lại của .NET vì phụ thuộc Xcode và Android SDK. MAUI 10 hết hỗ trợ 11/05/2027.

{% hint style="warning" %}
Đọc bài công bố .NET 11 rất dễ suy ra MAUI cũng được hỗ trợ tới 14/11/2028. Không đúng — MAUI theo policy riêng tại `dotnet.microsoft.com/platform/support/policy/maui`.
{% endhint %}

## C# 15

C# 15 là phiên bản ngôn ngữ mặc định cho project target `net11.0`.

* **Union types:** một giá trị thuộc đúng một trong tập kiểu đã khai báo, compiler tự chuyển đổi từ từng case type và kiểm tra `switch` có xử lý đủ case hay không.
* **Closed hierarchies:** `closed class` giới hạn việc kế thừa trực tiếp trong assembly khai báo, giúp compiler kiểm tra pattern trên cả hệ thống phân cấp. Union hợp khi cần gộp các kiểu có sẵn; closed hierarchy hợp khi bạn kiểm soát quan hệ kế thừa.
* **Collection expression arguments:** truyền comparer/factory ngay trong cú pháp collection expression.
* **Extension indexers** và **labeled `break`/`continue`** — dùng được mà không cần bật preview language version.

{% code title="union-types.cs" overflow="wrap" lineNumbers="true" %}
```csharp
ProductLookup result = new Product(42, "Mechanical keyboard");

string message = result switch
{
    Product product => $"Found {product.Name}",
    ProductNotFound missing => $"No product with ID {missing.Id}",
};

Console.WriteLine(message);

public sealed record Product(int Id, string Name);
public sealed record ProductNotFound(int Id);
public union ProductLookup(Product, ProductNotFound);
```
{% endcode %}

{% code title="collection-expression-arguments.cs" overflow="wrap" %}
```csharp
HashSet<string> names =
    [with(StringComparer.OrdinalIgnoreCase), "Alice", "ALICE", "Bob"];

Console.WriteLine(names.Count); // 2
```
{% endcode %}

Phần **memory safety vẫn ở trạng thái preview** — muốn dùng phải opt-in theo tài liệu C# 15.

Về F#, **F# 11** giảm allocation trong các phép toán collection của `FSharp.Core` và thêm cách giới hạn số tác vụ bất đồng bộ chạy song song.

## SDK và tooling

* **Native AOT CLI host bật mặc định:** các lệnh như `--help`, `--version` chạy mà không cần khởi động managed CLI.
* **MSBuild server giữ ấm giữa các lần gọi CLI**, giảm chi phí khởi động lặp lại; installer trên Linux/macOS nhỏ hơn nhờ dedup assembly.
* **File-based app mở rộng nhiều file** bằng `#:include`; solution filter tạo và sửa được từ CLI.
* **`dotnet watch`** thêm tích hợp Aspire app host, tự phục hồi sau crash và chọn thiết bị cho project mobile.
* **`dotnet test`** (trên Microsoft.Testing.Platform) có timeout theo run, giới hạn số test fail, báo tiến độ rõ hơn.
* **Container publishing** tạo image digest tái lập được qua `SOURCE_DATE_EPOCH`, bỏ qua upload layer đã tồn tại.
* **NuGet** thêm thiết lập tuổi package tối thiểu — chờ một khoảng thời gian trước khi bản mới đủ điều kiện được chọn.

## Runtime và hiệu năng

* **JIT** loại bỏ nhiều bounds check và branch dư thừa, devirtualization tốt hơn, gấp hằng số nhiều hơn (ví dụ tối ưu thêm `SequenceEqual` khi biết input lúc biên dịch).
* **Native AOT interface dispatch** dùng helper dùng chung, giảm code tại call site và tăng throughput cho workload nhiều interface call.
* **FP16 cho `Half`** trên x64 và Arm64 hỗ trợ, kèm API dựng và kết hợp vector mới.
* **In-process crash report logging** ghi managed stack trace, thông tin module và trạng thái runtime trước khi process thoát — trước đây chỉ có trên mobile, nay có cả Linux và macOS.
* **Runtime Async vẫn là preview:** bật bằng `<Features>runtime-async=on</Features>` trong project target `net11.0`, không cần `EnablePreviewFeatures`. Lợi ích rõ nhất là call stack "live" sạch hơn cho profiler và debugger.
* **Yêu cầu CPU tối thiểu nâng lên `x86-64-v2`** — thêm `CX16`, `POPCNT`, `SSE3`, `SSSE3`, `SSE4.1`, `SSE4.2` so với mức `x86-64-v1` trước đây; target ReadyToRun (R2R) lên `x86-64-v3` trên Windows và Linux. Trên Windows Arm64, mức tối thiểu nay yêu cầu tập lệnh `LSE`, R2R target là `armv8.2-a + RCPC`; Apple và Linux Arm64 không đổi mức tối thiểu.
* **Hệ quả:** .NET 11 **không chạy** trên phần cứng cũ và có thể in thông báo `The current CPU is missing one or more of the baseline instruction sets.` Build agent và máy ảo cần kiểm tra trước khi nâng cấp.

{% hint style="info" %}
Số liệu benchmark chi tiết nằm ở bài "Performance Improvements in .NET 11" của Stephen Toub. Luôn đo lại trên workload của bạn: throughput, startup time, memory và kích thước deploy phụ thuộc vào cách publish.
{% endhint %}

## Thư viện

* **Zstandard compression** vào `System.IO.Compression`, kèm API nén dạng span và kiểm tra CRC32 khi đọc entry ZIP.
* **Bốn adapter stream in-memory:** `ReadOnlyMemoryStream`, `WritableMemoryStream`, `ReadOnlySequenceStream`, `StringStream` — đưa dữ liệu phân mảnh cho API nhận `Stream` mà không phải copy thành buffer liền mạch.
* **`System.Text.Json`** hỗ trợ C# union, F# discriminated union và JSON Lines từ `IAsyncEnumerable`. Hỗ trợ F# union dùng reflection nên **không** dùng được với source generation, trimming hay Native AOT.
* **LINQ `FullJoin`** giữ phần tử không khớp ở cả hai phía — hợp cho bài toán đối soát hai danh sách.
* **`Process` API** có method một lần để chạy process, lấy output và exit code; API nâng cao cho phép kiểm soát handle kế thừa, khởi động ở trạng thái suspend.

## ASP.NET Core và Blazor

* **Async validation** chạy được với DataAnnotations bất đồng bộ — validator `await` được truy vấn database hay gọi dịch vụ ngoài thay vì block thread. Dùng cho Minimal APIs và form Blazor.
* **OpenAPI 3.2 là mặc định** cho tài liệu sinh ra; vẫn chọn được phiên bản cũ nếu toolchain chưa hỗ trợ.
* **SignalR authentication refresh:** làm mới xác thực trên kết nối dài mà không phải reconnect; component Blazor Interactive Server nhận được identity mới khi claim thay đổi.
* **`CacheView`** cache output render của một subtree trong static SSR — cache hit thì phát lại markup, không tạo lại component con và không chạy lifecycle.
* **Tự động pause circuit** khi tab trình duyệt không hoạt động (cần package và cấu hình riêng, không tự bật khi nâng cấp).
* **C# union trong JSON body** của Minimal APIs và MVC, mô tả bằng schema `anyOf`. Chỉ áp dụng cho JSON body, không áp dụng cho route/query/header/form binding — và cần classifier nếu nhiều case có cùng shape JSON.
* **`Microsoft.AspNetCore.Components.AI`** thêm component cho streaming chat, render tool, luồng phê duyệt, shared UI state. Package này **experimental và là prerelease suốt .NET 11**.

## EF Core 11

* **Yêu cầu bắt buộc .NET 11**, không chạy trên TFM cũ.
* Bỏ join dư thừa trong nhiều tình huống reference-navigation và split-query, cải thiện dịch `GroupBy`, dịch được `FullJoin` trên provider quan hệ hỗ trợ.
* Complex type và cột JSON dùng được trên entity map theo TPT/TPC.
* **Vector index và approximate vector search cho SQL Server là experimental** — đọc kỹ giới hạn trước khi đưa vào production.

## .NET MAUI 11

* **CoreCLR là runtime mặc định** trên mọi nền tảng, đưa app mobile/desktop về cùng nền tảng runtime với các workload .NET khác. Trên Apple, nơi không cho phép JIT, runtime dùng precompiled code và interpreter.
* **Native AOT là tùy chọn khi publish**, hỗ trợ Android vẫn experimental.
* **XAML Incremental Hot Reload** là **preview**, bật mặc định ở build Debug; cập nhật instance đang chạy, kể cả một số sửa đổi cấu trúc.
* **Khai báo XAML namespace ngầm định** — không phải lặp lại namespace chuẩn ở đầu mỗi file.
* **Windows dùng handler `CollectionView2` mặc định**, Android Shell chuyển sang kiến trúc handler-based.
* **`Microsoft.Maui.Controls.Compatibility` không còn ship** — app còn tham chiếu package này phải migrate.

{% hint style="warning" %}
Thay đổi runtime và handler khá sâu, nên test kỹ navigation, custom handler và publish có trimming. Màn hình dùng `CollectionView` dạng lưới nên được kiểm tra riêng vì Windows chuyển sang handler `CollectionView2`.
{% endhint %}

## Windows: WinUI, Windows Forms, WPF

* **WinUI 3** là framework UI native được khuyến nghị cho app desktop Windows mới, phân phối qua Windows App SDK.
* **Windows Forms** thêm chế độ visual style hiện đại dạng opt-in (theo app hoặc theo control), phản ứng với thiết lập hiển thị/accessibility của hệ thống, hoãn hiện form tới khi sẵn sàng, tạm ngưng vẽ khi cập nhật hàng loạt.
* **WPF** tập trung vào độ ổn định: sửa backdrop cửa sổ Fluent, lỗi window manager, dọn weak event; publish self-contained kèm native dependency cho app nạp assembly WPF mixed-mode.

## Breaking change đáng chú ý nhất: decimal và BigInteger

Từ .NET 11, chuyển đổi giữa `decimal` và `float`/`double`/`Half`/`BFloat16`, và từ `BigInteger` sang số thực, được **làm tròn đúng một lần** thay vì cắt hoặc làm tròn qua giá trị trung gian. Nghe như sửa lỗi, nhưng nó đổi kết quả số học.

{% code title="decimal-conversion.cs" overflow="wrap" %}
```csharp
decimal a = (decimal)1.23;
Console.WriteLine(a);   // 1.229999999999999982236431606
```
{% endcode %}

Hành vi cũ chỉ giữ **7 chữ số có nghĩa với nguồn `float` và 15 với nguồn `double`**, làm mất thông tin mà kiểu đích có thể biểu diễn. Hành vi mới làm tròn đúng một lần từ giá trị chính xác sang kiểu đích.

{% hint style="danger" %}
**Không có compatibility switch.** Nếu hằng số được tính lúc biên dịch, compiler của .NET 11 SDK có thể nhúng kết quả mới vào assembly **bất kể TFM đích** — build lại app target `net10.0` bằng SDK 11 vẫn có thể đổi giá trị.
{% endhint %}

Việc cần làm trước khi nâng cấp:

1. **Dùng decimal literal thay vì ép kiểu:** viết `decimal value = 123.4567m;` chứ không phải `(decimal)123.4567`.
2. **Rà code khởi tạo `decimal` từ `double`/`float`**, đặc biệt ở tính tiền và làm tròn.
3. **Kiểm tra schema database:** cột floating-point nào đáng lẽ phải là `decimal`/`numeric`.
4. **Soát ranh giới dữ liệu** — EF Core, P/Invoke C++, Protobuf, JSON.
5. **Kiểm tra IL của thư viện chia sẻ** target TFM cũ: hành vi mới áp dụng khi thư viện được dùng trong app target `net11.0`.
6. **Cập nhật test và giá trị serialize** đã ghi lại kết quả làm tròn cũ, kể cả chỗ dựa vào việc `BigInteger` cắt bit.

Nếu buộc phải tái tạo kết quả cũ, có thể format nguồn bằng `G7`/`G15` rồi parse lại — cách này làm tròn đúng số chữ số có nghĩa như thuật toán trước:

{% code title="convert-to-decimal-like-previous.cs" overflow="wrap" lineNumbers="true" %}
```csharp
using System.Globalization;

static decimal ConvertToDecimalLikePrevious(float value)
{
    Span<char> text = stackalloc char[32];
    value.TryFormat(text, out int length, "G7", CultureInfo.InvariantCulture);
    return decimal.Parse(text[..length], NumberStyles.Float, CultureInfo.InvariantCulture);
}

static decimal ConvertToDecimalLikePrevious(double value)
{
    Span<char> text = stackalloc char[32];
    value.TryFormat(text, out int length, "G15", CultureInfo.InvariantCulture);
    return decimal.Parse(text[..length], NumberStyles.Float, CultureInfo.InvariantCulture);
}

decimal fromFloat = ConvertToDecimalLikePrevious(14.1f);        // 14.1
decimal fromDouble = ConvertToDecimalLikePrevious(-123.4567);   // -123.4567
```
{% endcode %}

{% hint style="info" %}
Nếu giao thức hoặc định dạng file yêu cầu đúng bit pattern cũ của `float`/`double`/`Half`/`BFloat16`, hãy mã hóa bit pattern đó tường minh thay vì tạo lại qua phép chuyển đổi số.
{% endhint %}

## Bảo mật: đợt cập nhật 10/11/2026

.NET 11.0.0 ra mắt cùng đợt servicing tháng 11/2026 cho các bản còn hỗ trợ: **10.0.15**, **9.0.23**, **8.0.34**. Riêng release notes của 11.0.0 liệt kê **22 CVE**, trong đó:

* **5 lỗ hổng RCE trong Visual Studio:** CVE-2026-114151, CVE-2026-114152, CVE-2026-118745, CVE-2026-114158, CVE-2026-114159.
* **Nhiều lỗi DoS và elevation of privilege trong ASP.NET Core và .NET runtime**, cùng một số lỗi security feature bypass.

{% hint style="warning" %}
Đợt này có hai trường hợp không sửa được chỉ bằng cách nâng runtime. Với **CVE-2026-118747**, phải nâng package `System.Formats.Cbor` lên bản mới — cài runtime 9.0.23 là không đủ. Với **CVE-2026-118741**, lỗi nằm ở scaffold/template ASP.NET Core Identity, nên ứng dụng đã sinh ra phải được sửa và build lại.
{% endhint %}

**.NET 8 và .NET 9 không còn nhận bản vá sau 10/11/2026** — đây là lý do kỹ thuật quan trọng nhất để nâng cấp, không phải tính năng mới.

## Hệ sinh thái: hai thay đổi ngoài runtime

* **NuGet staged publishing (17/11/2026):** publisher đẩy package vào vùng staging để NuGet.org kiểm tra (malware scan, chữ ký, repository signing), package vẫn riêng tư cho tới khi maintainer có 2FA bấm Promote. Là tính năng opt-in, `dotnet nuget push` hiện có vẫn chạy; CLI staging có từ SDK .NET 11 RC2 với `dotnet package stage push`.
* **`Microsoft.Extensions.DocumentExtraction` (preview):** `ExtractAsync` trả về `ExtractionDocument` — cây section gồm text, bảng, hình, mỗi phần tử có `Sources` trỏ về trang gốc. Đổi provider mà không sửa code: PdfPig (in-process), vision model qua `IChatClient`, Mistral OCR, Azure AI Document Intelligence, Azure Content Understanding.

## Checklist nâng cấp

1. **Cập nhật SDK** trong `global.json` (nếu repo pin) và cài SDK tương ứng trên máy dev lẫn build agent.
2. **Đổi target framework** sang `net11.0`, giữ suffix nền tảng (`net11.0-windows`, `net11.0-android`…), nâng package và workload tương thích.
3. **Đọc danh sách breaking change** của .NET 11, gồm yêu cầu CPU tối thiểu mới. Chỉ cài SDK **không** tự retarget app.
4. **Chạy test và đo lại** dưới workload đại diện; xác thực publishing mode, base image container, native dependency và host triển khai.
5. **Xử lý riêng phần decimal** như mục trên — đây là lỗi âm thầm, không có exception.

{% code title="terminal" overflow="wrap" %}
```bash
dotnet new console -n HelloDotnet11 -f net11.0
dotnet run --project HelloDotnet11
```
{% endcode %}

## Kết luận

.NET 11 là bản STS đáng nâng cấp nếu bạn cần C# 15, tooling nhanh hơn, CoreCLR cho MAUI hoặc các cải tiến Blazor/EF Core — nhưng có ba điểm phải nhớ: **.NET 8 và .NET 9 đã hết hỗ trợ từ 10/11/2026**, **MAUI 11 hết hỗ trợ 09/05/2028 chứ không phải 14/11/2028**, và **breaking change decimal không có compatibility switch** (chỉ có workaround format `G7`/`G15` rồi parse lại). Với hệ thống cần vòng đời LTS, .NET 10 vẫn là lựa chọn hợp lệ đến 14/11/2028.

**Tài liệu tham khảo:**

* [Announcing .NET 11](https://devblogs.microsoft.com/dotnet/announcing-dotnet-11/)
* [What's new in .NET 11](https://learn.microsoft.com/dotnet/core/whats-new/dotnet-11/overview)
* [.NET 11 release notes (dotnet/core)](https://github.com/dotnet/core/blob/main/release-notes/11.0/README.md)
* [.NET support policy](https://dotnet.microsoft.com/platform/support/policy/dotnet-core)
* [.NET MAUI support policy](https://dotnet.microsoft.com/platform/support/policy/maui)
* [Breaking change: Decimal and BigInteger floating-point conversions](https://learn.microsoft.com/en-us/dotnet/core/compatibility/core-libraries/11/decimal-biginteger-floating-point-conversions)
* [What's new in ASP.NET Core 11](https://learn.microsoft.com/aspnet/core/release-notes/aspnetcore-11)
* [What's new in EF Core 11](https://learn.microsoft.com/ef/core/what-is-new/ef-core-11.0/whatsnew)
* [Introducing staged publishing on NuGet.org](https://devblogs.microsoft.com/dotnet/nuget-staged-publishing/)

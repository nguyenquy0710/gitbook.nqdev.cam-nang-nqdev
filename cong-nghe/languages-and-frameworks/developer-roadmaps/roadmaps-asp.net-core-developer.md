---
description: >-
  Roadmap ASP.NET Core Developer: lộ trình kỹ năng từ C#, EF Core, Web API tới
  testing, bảo mật và triển khai — kèm cách tự đánh giá mức hiện tại.
---

# Roadmaps: ASP.NET Core Developer

Lộ trình **ASP.NET Core Developer** trên [roadmap.sh/aspnet-core](https://roadmap.sh/aspnet-core) là một bản đồ kỹ năng dạng cây: đi từ nền tảng ngôn ngữ, qua framework, tới vận hành và bảo mật. Bài này tóm tắt lộ trình đó thành các chặng có thể tự kiểm tra, để bạn biết mình đang ở đâu và nên học gì tiếp.

## Bản đồ gốc

{% hint style="success" %}
Sơ đồ tương tác đầy đủ: [https://roadmap.sh/aspnet-core](https://roadmap.sh/aspnet-core)
{% endhint %}

Nên mở sơ đồ gốc song song khi đọc bài này — mỗi chặng dưới đây tương ứng một nhánh trên sơ đồ.

## Chặng 1 — Nền tảng ngôn ngữ và runtime

Không thể đi tiếp nếu thiếu phần này. Đây là nơi quyết định bạn viết code nhanh hay chậm về sau.

* Cú pháp C#, kiểu dữ liệu, `record`, `nullable reference types`.
* LINQ và `IEnumerable` vs `IQueryable` — hiểu khác biệt này để tránh truy vấn N+1.
* `async`/`await`, `Task`, `CancellationToken`.
* Dependency Injection và vòng đời `Singleton`/`Scoped`/`Transient`.
* .NET CLI: `dotnet new`, `build`, `run`, `publish`, `test`.

**Tự kiểm tra**: giải thích được vì sao inject `DbContext` vào `Singleton` là lỗi.

## Chặng 2 — Web framework cốt lõi

* Middleware pipeline và thứ tự đăng ký middleware.
* Routing, model binding, validation (`DataAnnotations`, FluentValidation).
* Minimal API vs Controller-based API — khi nào chọn loại nào.
* Cấu hình: `appsettings.json`, environment, Options pattern.
* Logging tích hợp và structured logging.

**Tự kiểm tra**: viết được middleware đo thời gian xử lý request và giải thích nó phải đặt ở đâu trong pipeline.

## Chặng 3 — Truy cập dữ liệu

* EF Core: migration, quan hệ, `Include`/`ThenInclude`, tracking vs `AsNoTracking`.
* Dapper hoặc raw SQL cho truy vấn phức tạp.
* Transaction, optimistic concurrency (`RowVersion`).
* Repository/Unit of Work — biết khi nào **không** cần dùng.

**Tự kiểm tra**: nhận ra được đoạn code gây N+1 và sửa bằng projection thay vì `Include`.

## Chặng 4 — Kiểm thử

* Unit test với xUnit/NUnit + Moq hoặc NSubstitute.
* `WebApplicationFactory` cho integration test ở mức HTTP.
* Testcontainers để test với database thật trong container.
* Biết phân biệt test nào cần mock, test nào nên dùng hạ tầng thật.

**Tự kiểm tra**: viết được integration test cho một endpoint có xác thực, chạy được trong CI.

## Chặng 5 — Bảo mật và xác thực

* Cookie authentication vs JWT bearer.
* ASP.NET Core Identity, hoặc tích hợp IdentityServer / OpenIddict / Entra ID.
* Authorization theo policy và theo claim.
* Các lỗi thường gặp: mass assignment, thiếu `[Authorize]`, CORS quá mở, lộ chi tiết lỗi.

**Tự kiểm tra**: giải thích được khi nào dùng JWT, khi nào nên dùng cookie + antiforgery.

## Chặng 6 — Hiệu năng và vận hành

* Caching: in-memory, distributed (Redis), response caching, output caching.
* `IHttpClientFactory` và tránh socket exhaustion.
* Health checks, metrics (OpenTelemetry), tracing.
* Đóng gói container, cấu hình theo môi trường, graceful shutdown.

**Tự kiểm tra**: đo được thời gian phản hồi p95 trước và sau khi thêm caching, có số liệu cụ thể.

## Chặng 7 — Triển khai

* CI/CD: build, test, publish artifact.
* Chạy sau reverse proxy (NGINX/HAProxy) và xử lý forwarded headers.
* Migration trong pipeline — và vì sao không nên chạy migration tự động ở mọi môi trường.
* Rollback và chiến lược zero-downtime.

## Cách dùng lộ trình này

1. Đọc từng chặng, tự chấm theo ba mức: **chưa biết / làm được với tài liệu / làm được không cần tài liệu**.
2. Chặng nào ở mức "chưa biết" và nằm sớm trong cây → học trước.
3. Với mỗi chặng, làm một dự án nhỏ thay vì chỉ đọc — ví dụ chặng 3 gắn với một API có 3 bảng quan hệ.
4. Quay lại bản đồ gốc mỗi 3–6 tháng; các nhánh mới (Native AOT, Minimal API mở rộng) được cập nhật thường xuyên.

{% hint style="info" %}
Đừng cố hoàn thành cả cây theo thứ tự tuyệt đối. Với người đã đi làm, cách hiệu quả nhất là chọn chặng gắn trực tiếp với công việc hiện tại, học đủ để làm xong, rồi mở rộng dần.
{% endhint %}

## Liên quan

* [Developer Roadmaps: Mô tả chi tiết](developer-roadmaps-mo-ta-chi-tiet.md) — giải thích cách đọc các sơ đồ roadmap.
* [Bảng phân loại cấp độ nhà phát triển .NET](bang-phan-loai-cap-do-nha-phat-trien-.net.md) — tiêu chí đánh giá Junior/Mid/Senior.
* [ClearPath cho Team .NET Core](clearpath-cho-team-.net-core.md) — áp dụng lộ trình cho cả team.

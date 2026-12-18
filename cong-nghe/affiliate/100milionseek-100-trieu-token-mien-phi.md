---
description: >-
  100milionseek: 100 triệu token DeepSeek V4.1 Flash miễn phí, API tương thích
  OpenAI. Cách bắt đầu, giới hạn, gói pass và bảng giá.
---

# 100milionseek: 100 triệu token miễn phí

**100milionseek** là một dịch vụ API tương thích OpenAI, phục vụ model **DeepSeek V4.1 Flash 1214** (model id `deepseek-v4.1-flash-free`). Điểm hấp dẫn: bạn nhận **100.000.000 token miễn phí ngay khi đăng ký**, không cần thẻ, không cần nạp tiền. Bài này đi thẳng vào thực tế: nhận token, gọi API, hiểu giới hạn, và quyết định có cần mua pass hay không.

> *Disclosure: bài viết chứa link giới thiệu (affiliate) của 100milionseek. Nếu bạn đăng ký qua link đó, người viết có thể nhận hoa hồng. Bạn **không phải trả thêm khoản nào** — giá dịch vụ giữ nguyên như khi đăng ký trực tiếp. 100milionseek **không liên kết với DeepSeek hay OpenAI**.*

👉 Đăng ký qua link giới thiệu: [**https://100milionseek.top/?ref=th2ynmkz**](https://100milionseek.top/?ref=th2ynmkz)

## 1. Tổng quan dịch vụ <a href="#tong-quan" id="tong-quan"></a>

100milionseek bán **một model duy nhất** qua API chuẩn OpenAI. Không có marketplace nhiều provider, không có nhiều model để chọn — bạn gọi `deepseek-v4.1-flash-free` và nhận về câu trả lời từ bản DeepSeek V4.1 Flash 1214 thật.

Ba đặc điểm định hình toàn bộ cách dịch vụ hoạt động:

* **Token miễn phí là một lần duy nhất** — 100.000.000 token khi đăng ký, **không refill**, không gia hạn. Dùng hết là hết; muốn thêm phải mua pass.
* **Pass thay thế allowance, không cộng thêm** — khi mua pass, lượng token/ngày của pass **thay thế** 100M miễn phí, không phải cộng dồn.
* **Một tài khoản cho một người** — đăng ký bằng email + kiểm tra người thật qua Cloudflare Turnstile. Bot/farm bị chặn; domain email tạm thời hoặc không liên lạc được bị từ chối.

**Thông tin kết nối:**

* Base URL: `https://100milionseek.top/v1`
* Model id: `deepseek-v4.1-flash-free`
* JEV judge model: `jev-1.13-free`


## 2. Giới hạn kỹ thuật và mã lỗi <a href="#gioi-han" id="gioi-han"></a>

Trước khi viết code, hãy nắm các giới hạn này để tránh bị 429/503 bất ngờ.

* **Context:** 198K token input, tối đa 64K token output, body request tối đa 4MB.
* **Song song:** tối đa **5 request đồng thời** mỗi tài khoản. Vượt quá sẽ trả `429 session_limit_reached`.
* **RPM miễn phí:** 5 request/phút (xem bảng pass ở mục 3 nếu cần cao hơn).

**Endpoint chính:**

| Method | Path | Mô tả |
|---|---|---|
| GET | `/v1/models` | Danh sách model |
| POST | `/v1/chat/completions` | Chat completions (streaming + tools) |
| POST | `/v1/systemone` | JEV judge: model + state + questions → xác suất |
| GET | `/api/status` | Trạng thái dịch vụ |
| GET | `/health` | Health check |

**Header quota (trả về trên mỗi response):**

* `x-quota-limit` — tổng allowance
* `x-quota-used` — đã dùng
* `x-quota-remaining` — còn lại
* `x-quota-reset` — thời điểm reset

**Mã lỗi cần biết:**

* `429 daily_quota_exceeded` — hết quota ngày (pass) hoặc hết 100M (free).
* `429 session_limit_reached` — vượt số request đồng thời cho phép.
* `503` — upstream bão hòa/busy; retry sau.
* `502 upstream_error` — lỗi upstream; **request thất bại không bị trừ token**.
* Stream bị huỷ giữa chừng **vẫn bị tính token** từ prompt + phần text đã gửi.

{% hint style="warning" %}
Stream bị cancel vẫn tính token từ prompt + phần text đã gửi. Nếu bạn tự huỷ stream giữa chừng, vẫn mất token tương ứng — đừng coi cancel là "miễn phí".
{% endhint %}

## 2.1 Hiệu năng và độ tin cậy (dữ liệu thực từ status page) <a href="#hieu-nang" id="hieu-nang"></a>

Không chỉ "miễn phí" — dịch vụ này đang phục vụ thực tế với quy mô lớn. Số liệu lấy từ [status page](https://100milionseek.top/status) và `/api/status`:

* **Uptime/trạng thái:** `operational` cho cả gói free và paid; tỷ lệ thành công 24h gần đây **~99,2% (free)** và **~99,3% (paid)**.
* **Quy mô:** hơn **118.000 tài khoản**, tổng đã phục vụ **~2,33 nghìn tỷ token**; chỉ 24h qua đã xử lý **~56,7 tỷ token** trên **~814.000 request**.
* **Tốc độ:** throughput **~130 token/giây**; TTFT p50 **~7s**, p95 **~44s**; latency p50 **~15,6s**. Header `x-qos` luôn báo `full` — mọi token stream ở tốc độ đầy đủ.
* **Chất lượng model:** context **198K token**, output tối đa **65.536 token**, **streaming + tool/function calling** đều bật.
* **QoS per stream:** **50 token/giây/stream**; session limit **5 request đồng thời** (free).

**Milestone bonus — toàn cộng đồng cùng hưởng:** khi tổng token phục vụ của dịch vụ vượt các ngưỡng 1 tỷ / 10 tỷ / 100 tỷ / 1 nghìn tỷ, **mọi tài khoản** được tăng daily allowance lên 200M / 300M / 400M / 500M token trong 2–7 ngày. Đây là lý do nên theo dõi [status page](https://100milionseek.top/status) — đôi khi bạn được "bonus" mà không phải mua pass.

{% hint style="info" %}
Các con số hiệu năng (TTFT, latency) thay đổi theo tải thời điểm. Nếu bạn cần độ trễ thấp cho production, hãy đo thử với prompt thực tế của mình trước khi cam kết.
{% endhint %}

## 3. Gói pass (tùy chọn) và bảng giá <a href="#pass" id="pass"></a>

Free đủ để thử và làm side project. Nếu cần throughput cao hơn hoặc token nhiều hơn mỗi ngày, có các pass trả phí (trả trước):

{% tabs %}
{% tab title="So sánh pass (30d)" %}
| Gói | Giá | Token/ngày | RPM | Concurrent | Ghi chú |
|---|---|---|---|---|---|
| **Free** | $0 | 100M (một lần) | 5 | 5 | Standard image limit |
| **Boost** | $2 | 100M | 8 | 6 | — |
| **Priority** | $5 | 200M | 10 | 8 | — |
| **Priority+** | $9 | 300M | 15 | 10 | Extra retries, không giới hạn ảnh |
| **Priority++** | $14 | 1B | 30 | 20 | Extra retries, không giới hạn ảnh |
{% endtab %}
{% tab title="Thanh toán" %}
* **Crypto (không phí):** USDC/USDT trên Base / BNB Chain / Polygon / TRON.
* **Card/PayPal qua Creem (giá đã gồm phí provider):**
  * Boost: card $3 / PayPal $3,49
  * Priority: card $7 / PayPal $7,69
  * Priority+: card $11 / PayPal $11,89
  * Priority++: card $19 / PayPal $20,19
* **Gia hạn:** tự động trừ từ số dư nếu đủ; có thể tắt. **Không tự trừ thẻ/ví** — không có auto-charge.
* **Theo năm:** mua theo năm được **2 tháng miễn phí** (tương đương trả 10 tháng).
{% endtab %}
{% endtabs %}

{% hint style="info" %}
Pass **thay thế** allowance miễn phí, không cộng dồn. Mua Boost $2/30d nghĩa là bạn có 100M/ngày thay vì 100M một lần — không phải 100M + 100M.
{% endhint %}

**Chương trình OSS:** maintainer open source được cấp **Priority+ miễn phí**. Xem `/oss` và gửi yêu cầu tại [100milionseek.top/oss](https://100milionseek.top/oss).

## 4. Tích hợp trong vài phút <a href="#tich-hop" id="tich-hop"></a>

API tương thích OpenAI, nên SDK hiện có chỉ cần đổi `baseURL` và `apiKey`. Model hỗ trợ **streaming** và **tool/function calling**, nên bạn có thể dùng trực tiếp trong agent (Claude Code, OpenCode, Cline, Cursor, Aider…) mà không cần adapter riêng. Theo dõi header `x-quota-remaining` để biết còn bao nhiêu allowance.

{% code title="OpenAI SDK (Node.js)" overflow="wrap" lineNumbers="true" %}
```javascript
import OpenAI from 'openai';

const client = new OpenAI({
  baseURL: 'https://100milionseek.top/v1',
  apiKey: process.env.HMS_API_KEY,
});

const res = await client.chat.completions.create({
  model: 'deepseek-v4.1-flash-free',
  messages: [{ role: 'user', content: 'Xin chào!' }],
});
console.log(res.choices[0].message.content);
```
{% endcode %}

**Dùng với Claude Code (qua claude-code-router):**

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
export HMS_API_KEY=your_key_here
ccr code --api_base_url https://100milionseek.top/v1/chat/completions
```
{% endcode %}

Cũng tương thích với **OpenCode, Cline, Cursor, Aider, Continue** và mọi client nói chuyện được với API OpenAI.

## 5. Endpoint JEV judge (`/v1/systemone`) <a href="#jev" id="jev"></a>

Ngoài chat completions, 100milionseek cung cấp endpoint **JEV judge** — dùng model `jev-1.13-free` để đánh giá xác suất. Bạn gửi `model` + `state` + `questions`, nhận về **xác suất** cho từng câu hỏi. Chi phí **0,2 token cho mỗi token** xử lý.

Use case: chấm điểm câu trả lời, phân loại, ranking candidate — nơi bạn cần một "judge" rẻ và nhanh thay vì gọi model lớn.

## 6. Ai phù hợp / không phù hợp <a href="#phu-hop" id="phu-hop"></a>

| Bạn là | Phù hợp? | Vì sao |
|---|---|---|
| Side project, bot, tool nội bộ | ✅ Rất phù hợp | 100M token miễn phí đủ chạy lâu, không phí thuê bao |
| Dev thử nghiệm DeepSeek V4.1 Flash | ✅ Phù hợp | Model thật, API chuẩn OpenAI, tích hợp trong phút |
| Maintainer open source | ✅ Phù hợp | Priority+ miễn phí qua chương trình OSS |
| Hệ thống lớn cần SLA/cam kết | ⚠️ Cân nhắc | Một model, một provider; xem status page và trao đổi support trước |
| Cần nhiều model (GPT, Claude…) | ❌ Không phù hợp | Dịch vụ chỉ phục vụ DeepSeek V4.1 Flash |

## 7. Đăng ký và bắt đầu <a href="#dang-ky" id="dang-ky"></a>

1. Truy cập [**https://100milionseek.top/?ref=th2ynmkz**](https://100milionseek.top/?ref=th2ynmkz).
2. Nhấn **Sign up**, nhập email (không dùng domain tạm thời) và vượt kiểm tra Cloudflare Turnstile.
3. Xác minh email nếu được yêu cầu.
4. Vào **Dashboard**, tạo API key.
5. Gọi thử với snippet ở mục 4; kiểm tra header `x-quota-remaining` để theo dõi allowance.

👉 Link trực tiếp: [signup](https://100milionseek.top/signup) · [dashboard](https://100milionseek.top/dashboard) · [pricing](https://100milionseek.top/pricing) · [docs](https://100milionseek.top/docs)

## 8. Những điều cần nhớ (và không nên hiểu sai) <a href="#luu-y" id="luu-y"></a>

* **100M token là một lần**, không refill. Hết là hết — không có "mỗi tháng 100M".
* **Pass thay thế, không cộng dồn** allowance miễn phí.
* **Giá pass ở trên là theo trang pricing hiện tại**; có thể thay đổi. Luôn kiểm tra [pricing](https://100milionseek.top/pricing) trước khi mua.
* **Không phải DeepSeek chính thức** và **không liên kết OpenAI** — đây là dịch vụ bên thứ ba phục vụ model DeepSeek.
* FAQ trên site có nhắc **milestone bonus** và cách **ẩn phần "thinking"** trong câu trả lời; bài này không diễn giải chi tiết để tránh sai lệch — xem trực tiếp trên site nếu cần.
* Theo dõi tình trạng dịch vụ tại [status](https://100milionseek.top/status), liên hệ qua [support](https://100milionseek.top/support) / [chat](https://100milionseek.top/chat), và X [@100milionseek](https://x.com/100milionseek).

## 9. Kết luận <a href="#ket-luan" id="ket-luan"></a>

Nếu bạn muốn thử DeepSeek V4.1 Flash mà không muốn mở tài khoản DeepSeek hay nạp tiền, 100milionseek là một cửa vào hợp lý: **100 triệu token miễn phí, API chuẩn OpenAI, tích hợp trong vài phút**. Giới hạn rõ ràng (một model, một lần allowance, 5 concurrent) và pass trả phí nếu bạn cần throughput cao hơn. Hãy đọc kỹ header quota và mã lỗi trước khi đưa vào production.

> 🚀 **Bắt đầu với 100milionseek:** [**https://100milionseek.top/?ref=th2ynmkz**](https://100milionseek.top/?ref=th2ynmkz)\
> Đăng ký, lấy API key trong Dashboard, và gọi thử model `deepseek-v4.1-flash-free`.

**Nguồn tham khảo:**

* [Trang chủ](https://100milionseek.top)
* [Đăng ký](https://100milionseek.top/signup)
* [Bảng giá](https://100milionseek.top/pricing)
* [Tài liệu](https://100milionseek.top/docs)
* [Trạng thái dịch vụ](https://100milionseek.top/status)
* [Hỗ trợ](https://100milionseek.top/support)
* [Chat](https://100milionseek.top/chat)
* [Chương trình OSS](https://100milionseek.top/oss)
* [X @100milionseek](https://x.com/100milionseek)

*Thông tin giá, giới hạn và endpoint trong bài được lấy từ trang 100milionseek.top và có thể thay đổi theo thời điểm.*
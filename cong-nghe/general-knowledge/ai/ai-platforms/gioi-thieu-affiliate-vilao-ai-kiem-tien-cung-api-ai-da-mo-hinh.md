---
description: >-
  Vilao AI — marketplace 300+ model AI qua một API tương thích OpenAI, kèm
  hướng dẫn chương trình affiliate: lấy link, theo dõi và tích hợp API.
cover: >-
  https://raw.githubusercontent.com/nqdev-storage/s3-001/main/gitbook/blogs/cong-nghe/general-knowledge/ai/ai-platforms/vilao-ai-hero.png
coverY: 0
---

# Giới thiệu Affiliate Vilao AI: kiếm tiền cùng API AI đa mô hình

Tích hợp AI vào sản phẩm luôn vướng hai bài toán quen thuộc: **chi phí** và **khoá model**. Mỗi nhà cung cấp một khoá API riêng, một bảng giá riêng, một format request riêng. Khi model tốt hơn ra đời ở nơi khác, bạn lại phải viết lại lớp adapter, đổi biến môi trường, test lại toàn bộ luồng.

**Vilao AI** tiếp cận theo hướng ngược lại: gom **300+ mô hình AI** về sau **một API duy nhất tương thích OpenAI**, tính phí theo token, không phí thuê bao. Và đi kèm nền tảng đó là một chương trình **affiliate (tiếp thị liên kết)** cho người làm kỹ thuật, agency và người viết nội dung công nghệ.

> *Disclosure: bài viết này chứa link giới thiệu (affiliate) của Vilao AI. Nếu bạn đăng ký và sử dụng qua link đó, người viết có thể nhận được hoa hồng từ Vilao AI. Bạn **không phải trả thêm bất kỳ khoản nào** — giá dịch vụ giữ nguyên như khi đăng ký trực tiếp.*

Bài viết gồm hai phần: giới thiệu chương trình affiliate một cách thẳng thắn, và phần kỹ thuật đủ để bạn tích hợp API thật trong 5 phút.

***

### **Vilao AI là gì?** <a href="#user-content-vilao-la-gi" id="user-content-vilao-la-gi"></a>

Vilao AI tự định vị là **AI Models Marketplace** — chợ mô hình AI: bạn không mua gói tháng của từng hãng, mà nạp tiền vào một ví và gọi model qua một cổng API chung.

* **300+ mô hình:** nhiều dòng model khác nhau, mỗi model có thể có nhiều provider cùng bán.
* **Một API duy nhất:** tương thích OpenAI, thêm cả tương thích Anthropic và Gemini ở các endpoint tương ứng.
* **Tính phí theo token:** trả cho đúng lượng input/output token đã dùng, **không có phí thuê bao**.
* **Cơ chế P2P:** provider độc lập đăng bán năng lực model, người dùng chọn nơi rẻ/phù hợp nhất.
* **Model alias:** gom nhiều subscription cùng một model vào một alias để failover, load balancing và tối ưu chi phí.

👉 Đăng ký qua link giới thiệu: [**https://vilao.ai/r/REFLPJNg0rM**](https://vilao.ai/r/REFLPJNg0rM)

Chi tiết nền tảng xem tại [vilao.ai/vi](https://vilao.ai/vi) và [tài liệu giới thiệu](https://vilao.ai/vi/docs/introduction).

Vì là chợ P2P, mỗi model có thể có nhiều provider cùng bán. Trang **Providers** công khai uptime và trạng thái sức khoẻ của từng nhà cung cấp — yếu tố quyết định giá và độ ổn định bạn thực sự nhận được:

<figure><img src="https://raw.githubusercontent.com/nqdev-storage/s3-001/main/gitbook/blogs/cong-nghe/general-knowledge/ai/ai-platforms/vilao-ai-providers.png" alt="Vilao AI - danh sách provider LLM API và uptime" width="720"><figcaption><p>Danh sách provider trên Vilao AI, kèm uptime và trạng thái healthy/degraded. Ảnh: vilao.ai</p></figcaption></figure>

### **Vì sao chương trình affiliate này đáng làm?** <a href="#user-content-vi-sao-dang-lam" id="user-content-vi-sao-dang-lam"></a>

Affiliate AI không giống affiliate mỹ phẩm: người mua là dev, họ đọc docs trước khi trả tiền. Ba nhóm phù hợp nhất:

* **Developer có sản phẩm dùng AI:** bạn đã viết blog, repo, tool nội bộ. Chèn link vào README, bài hướng dẫn, template là cách tự nhiên nhất.
* **Agency / team outsource:** khách hàng hỏi "dùng model nào rẻ" — bạn giới thiệu nền tảng mình đang chạy thật, kèm cấu hình mẫu.
* **Người viết nội dung kỹ thuật:** bài so sánh model, hướng dẫn tích hợp, đánh giá chi phí đều là nội dung có ý định mua cao.

Lý do kỹ thuật khiến nó dễ chuyển đổi: **rào cản tích hợp thấp**. Vì API tương thích OpenAI, người đọc chỉ cần đổi `baseURL` — không phải học SDK mới, không phải refactor. Một thay đổi 3 dòng là chạy được.

### **Affiliate hoạt động thế nào?** <a href="#user-content-affiliate-hoat-dong" id="user-content-affiliate-hoat-dong"></a>

#### Lấy link

1. Đăng ký tài khoản Vilao AI.
2. Vào **Console** → tìm mục **Affiliate / Referral** (thường nằm trong nhóm tài khoản hoặc thanh toán của Console).
3. Sao chép link giới thiệu của bạn (dạng `https://vilao.ai/r/<mã>`).
4. Gắn link vào nội dung; người đọc bấm vào và đăng ký thì được ghi nhận cho bạn.

<!-- TODO: xác nhận lại tên menu Affiliate trong Console sau khi đăng nhập, hiện chưa kiểm chứng được -->

#### Cách link được ghi nhận

Link mang mã định danh của bạn. Khi người đọc truy cập qua link rồi đăng ký tài khoản, hệ thống gắn tài khoản đó với mã của bạn. Các lần nạp tiền sau đó của tài khoản ấy mới là phần phát sinh hoa hồng — vì vậy nội dung nên nhắm tới người **sẽ dùng lâu dài**, không phải người thử một lần.

> 👉 Link giới thiệu của người viết: [**https://vilao.ai/r/REFLPJNg0rM**](https://vilao.ai/r/REFLPJNg0rM)

#### Theo dõi ở đâu

Toàn bộ số liệu nằm trong mục **Affiliate/Referral** của Console: số lượt click, số tài khoản đã đăng ký, trạng thái ghi nhận.

{% hint style="warning" %}
**Mức hoa hồng và điều kiện chi trả hiển thị trong Console (mục Affiliate/Referral) sau khi đăng nhập.** Các thông tin này không công bố công khai trên trang chủ, nên hãy kiểm tra trong Console trước khi cam kết con số cụ thể với người đọc của bạn.

<!-- TODO: bổ sung số liệu hoa hồng từ Console -->
{% endhint %}

<!-- TODO: ảnh dashboard affiliate trong Console cần chụp sau khi đăng nhập (không truy cập được từ ngoài) -->

### **Bắt đầu dùng Vilao AI trong 5 phút** <a href="#user-content-bat-dau" id="user-content-bat-dau"></a>

#### Bước 1 — Tạo API key

Vào trang **LLM API Keys**, tạo key mới. Key có dạng `sk-...`. Mỗi key giữ cấu hình riêng, gồm cả **routing strategy**:

* **`round-robin`** (mặc định): xoay vòng giữa các provider đã subscribe.
* **`fallback`**: dùng provider chính, lỗi mới nhảy sang provider dự phòng.
* **`cheapest`**: ưu tiên provider có giá thấp nhất tại thời điểm gọi.

#### Bước 2 — Subscribe model trong Marketplace

Đây là điểm khác biệt lớn nhất so với API thông thường: **model phải được subscribe trong chính API key đang dùng**. Nếu key chưa subscribe model đó, request trả về **403**. Ngoài ra, khi số dư bằng 0, request bị chặn ngay từ cổng Vilao, không tới được provider.

Sau khi subscribe, trang Marketplace/LLM API Keys hiển thị **endpoint** dành cho key của bạn. Base URL có dạng:

```text
https://<endpoint>/v1
```

{% hint style="info" %}
`<endpoint>` là giá trị thật lấy từ Console sau khi subscribe — **không phải một domain cố định**. Đừng hard-code domain suy đoán; luôn copy từ trang quản lý key.
{% endhint %}

Marketplace hiển thị từng model kèm giá theo 1M token và số seller đang bán model đó, để bạn so sánh trước khi subscribe:

<figure><img src="https://raw.githubusercontent.com/nqdev-storage/s3-001/main/gitbook/blogs/cong-nghe/general-knowledge/ai/ai-platforms/vilao-ai-models.png" alt="Vilao AI - chợ model LLM, so sánh giá theo 1M token" width="720"><figcaption><p>Trang Models: mỗi model kèm số seller và biểu đồ giá input/output trên 1M token. Ảnh: vilao.ai</p></figcaption></figure>

#### Bước 3 — Gọi API

Vì tương thích OpenAI, dùng lại SDK hiện có. Chỉ đổi `baseURL` và `apiKey`:

{% code title="Node.js — OpenAI SDK" overflow="wrap" lineNumbers="true" %}
```js
import OpenAI from "openai";

const client = new OpenAI({
  // Thay bằng endpoint thật hiển thị trong Console sau khi subscribe model
  baseURL: "https://<endpoint>/v1",
  apiKey: process.env.VILAO_API_KEY, // sk-...
});

const res = await client.chat.completions.create({
  model: "claude-haiku-4-5",
  messages: [
    { role: "system", content: "Trả lời ngắn gọn, bằng tiếng Việt." },
    { role: "user", content: "Tóm tắt sự khác biệt giữa P2P và CDN trong 3 gạch đầu dòng." },
  ],
});

console.log(res.choices[0].message.content);
console.log(res.usage); // theo dõi input/output token để tính chi phí
```
{% endcode %}

{% tabs %}
{% tab title="cURL (OpenAI-compatible)" %}
{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
curl -X POST "https://<endpoint>/v1/chat/completions" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $VILAO_API_KEY" \
  -d '{
    "model": "claude-haiku-4-5",
    "messages": [
      { "role": "user", "content": "Xin chào Vilao AI!" }
    ]
  }'
```
{% endcode %}
{% endtab %}
{% tab title="Anthropic SDK" %}
{% code title="Node.js — Anthropic SDK" overflow="wrap" lineNumbers="true" %}
```js
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic({
  baseURL: "https://<endpoint>",
  apiKey: process.env.VILAO_API_KEY,
  // Vilao dùng header x-api-key cho SDK Anthropic
  defaultHeaders: { "x-api-key": process.env.VILAO_API_KEY },
});

const msg = await client.messages.create({
  model: "claude-sonnet-4-6",
  max_tokens: 512,
  messages: [{ role: "user", content: "Giải thích CQRS trong 2 câu." }],
});
```
{% endcode %}
{% endtab %}
{% endtabs %}

**Xác thực theo từng SDK:**

| SDK | Header |
| --- | --- |
| OpenAI / Gemini | `Authorization: Bearer sk-...` |
| Anthropic | `x-api-key: sk-...` |

{% hint style="danger" %}
Không hỗ trợ `x-goog-api-key` và không hỗ trợ query param `?key=`. Dùng đúng header ở trên, nếu không sẽ nhận **401**.
{% endhint %}

Toàn bộ luồng trên khớp với tài liệu chính thức — nếu bạn muốn đối chiếu trước khi viết code, docs có quickstart riêng cho từng SDK và từng IDE:

<figure><img src="https://raw.githubusercontent.com/nqdev-storage/s3-001/main/gitbook/blogs/cong-nghe/general-knowledge/ai/ai-platforms/vilao-ai-docs-quickstart.png" alt="Vilao AI - tài liệu API và quickstart tích hợp" width="720"><figcaption><p>Trang tài liệu Vilao AI: gọi LLM API, tích hợp Claude Code / Codex / Cursor, quản lý key. Ảnh: vilao.ai</p></figcaption></figure>

### **Bảng model & giá tham khảo** <a href="#user-content-bang-gia" id="user-content-bang-gia"></a>

Giá dưới đây **tại thời điểm 11/2026**, đơn vị **USD / 1M token** (trừ cột ghi chú per-request). Mỗi model có nhiều provider cùng bán với giá và chất lượng khác nhau — luôn xem [trang models](https://vilao.ai/vi/docs/models) để lấy giá realtime.

{% tabs %}
{% tab title="Tính theo token" %}
| Model | Context | Giá vào /1M | Giá ra /1M | Ghi chú |
| --- | --- | --- | --- | --- |
| `claude-sonnet-4-6` | 200K | $0.126 | $0.63 | Đang -30% (giá gốc $0.18 / $0.90), min $0.0004/request, thành công 99.0%, độ trễ ~19.3s |
| `claude-opus-4-6` | 1.0M | $0.21 | $1.05 | Đang -30%, min $0.0004/request |
| `claude-haiku-4-5` | 200K | $0.042 | $0.21 | Đang -30%, min $0.0002/request |
| `deepseek-v4.1-flash` | 1.0M | $0.012 | $0.049 | Provider `chib`, min $0.00012/request |
{% endtab %}
{% tab title="Tính theo request" %}
| Model | Context | Giá vào /1M | Giá ra /1M | Ghi chú |
| --- | --- | --- | --- | --- |
| `deepseek-v4.1-flash-1017` | 1.0M | — | — | **Per-request $0.0004**, provider `dcs`, thành công 99.7% |
| `kimi-k3` | — | — | — | **Per-request $0.0016**, provider `spd` |
{% endtab %}
{% endtabs %}

**Hai kiểu tính phí cần phân biệt:**

* **Per-token:** tính theo input/output token thực tế. Prompt dài → tốn hơn. Phù hợp khi tải không đều.
* **Per-request:** giá cố định mỗi request, không phụ thuộc độ dài. Rất lợi khi prompt ngắn nhưng gọi nhiều (classification, router, extract field).

> Với model có **minimum per request**, một prompt rất ngắn vẫn bị tính mức tối thiểu. Đánh giá chi phí chỉ bằng giá /1M token sẽ sai.

Nếu chưa biết bắt đầu từ model nào, xem bảng xếp hạng theo lượt dùng và đánh giá thực tế — model đông người dùng thường là lựa chọn an toàn để demo trong bài viết của bạn:

<figure><img src="https://raw.githubusercontent.com/nqdev-storage/s3-001/main/gitbook/blogs/cong-nghe/general-knowledge/ai/ai-platforms/vilao-ai-ranking.png" alt="Vilao AI - bảng xếp hạng model và provider theo lượt dùng" width="720"><figcaption><p>Bảng xếp hạng model và provider theo lượt sử dụng, đánh giá 24h. Ảnh: vilao.ai</p></figcaption></figure>

### **Định dạng API & endpoint chính** <a href="#user-content-endpoint" id="user-content-endpoint"></a>

| Nhóm | Endpoint |
| --- | --- |
| Chat (OpenAI-compatible) | `POST /v1/chat/completions`, `POST /v1/completions`, `POST /v1/responses` |
| Anthropic Messages | `POST /v1/messages`, `POST /v1/messages/count_tokens` |
| Gemini | `POST /v1beta/models/{model}:generateContent` |
| Ảnh | `POST /v1/images/generations`, `POST /v1/images/edits` |
| Audio | `POST /v1/audio/speech`, `/v1/audio/transcriptions`, `/v1/audio/translations` |
| Video | `POST /v1/videos`, `GET /v1/videos/{id}` |
| Embeddings | `POST /v1/embeddings` |
| Danh sách model | `GET /v1/models`, `GET /v1beta/models` |

Video là luồng **async hai bước**: tạo job rồi poll `GET /v1/videos/{id}` cho tới khi có kết quả.

### **Mã lỗi HTTP thường gặp** <a href="#user-content-ma-loi" id="user-content-ma-loi"></a>

Lỗi trả về dạng JSON thống nhất:

{% code title="Cấu trúc lỗi" overflow="wrap" %}
```json
{
  "error": {
    "message": "Mô tả lỗi chi tiết",
    "type": "invalid_request_error",
    "code": "model_not_found"
  }
}
```
{% endcode %}

`message` mô tả lỗi cụ thể, `type` là nhóm lỗi, `code` là mã lỗi **dạng chuỗi** — đọc `message` trước khi đoán nguyên nhân.

| Mã | Ý nghĩa | Cách xử lý |
| --- | --- | --- |
| `400` | Request sai định dạng (thiếu field, sai kiểu) | Kiểm tra body so với docs endpoint; log nguyên response |
| `401` | Thiếu hoặc sai API key | Kiểm tra header đúng SDK (`Bearer` vs `x-api-key`), key còn hiệu lực |
| `402` | Số dư không đủ | Nạp thêm tiền — request bị chặn trước khi tới provider |
| `403` | Model chưa subscribe trong key đang dùng | Vào Marketplace subscribe model cho đúng key |
| `404` | Sai endpoint hoặc model không tồn tại | Kiểm tra lại base URL và model ID |
| `429` | Vượt rate limit | Retry có backoff, giảm concurrency |
| `500` / `502` / `503` | Lỗi phía provider/upstream | Retry; nếu lặp lại, đổi provider hoặc dùng alias failover |

{% hint style="info" %}
`403` là lỗi gây nhầm lẫn nhất với người mới: key hợp lệ, tiền vẫn còn, nhưng model chưa được subscribe trong key đó. Đọc `error.message` trước khi đoán.
{% endhint %}

### **Kinh nghiệm làm affiliate hiệu quả** <a href="#user-content-kinh-nghiem" id="user-content-kinh-nghiem"></a>

**Nội dung chuyển đổi tốt:**

* **Bài so sánh chi phí có số thật:** bảng token/1M giữa các model cho cùng một tác vụ, kèm hoá đơn thực tế của bạn.
* **Hướng dẫn tích hợp gắn với sản phẩm cụ thể:** "thêm AI tóm tắt vào bot Telegram", "dùng Vilao làm backend cho Continue/Cline".
* **Bài về tối ưu chi phí:** chọn `cheapest`, dùng per-request cho tác vụ ngắn, đặt model alias để failover — đây là nội dung dev chủ động tìm.
* **Case study cá nhân:** log lỗi 403/402 bạn từng gặp và cách sửa. Rất thực, rất khó copy.

**Sai lầm hay gặp:**

* **Hứa con số hoa hồng cụ thể** khi chưa mở Console xem. Mức hoa hồng và điều kiện chi trả nằm trong mục Affiliate/Referral của Console; kiểm tra trước, đừng suy đoán.
* **Nhồi link quá nhiều.** Ba điểm chèn tự nhiên (giới thiệu → cơ chế → CTA) là đủ và đọc dễ chịu hơn.
* **Không nêu disclosure.** Với nội dung kỹ thuật, một dòng minh bạch ở đầu bài làm tăng độ tin cậy chứ không giảm.
* **Chỉ nói ưu điểm.** Dev tin bài có nêu cả giới hạn: phải subscribe model, không hỗ trợ `?key=`, chi phí tối thiểu mỗi request.
* **Dùng lại domain endpoint suy đoán trong code mẫu.** Luôn để dạng `https://<endpoint>/v1` và nhắc người đọc copy từ Console — code sai endpoint làm hỏng cả bài.

### **Affiliate vs Reseller** <a href="#user-content-affiliate-vs-reseller" id="user-content-affiliate-vs-reseller"></a>

Vilao AI có **hai chương trình khác nhau**. Đừng lẫn lộn khi viết bài.

| Tiêu chí | Affiliate (tiếp thị liên kết) | Reseller |
| --- | --- | --- |
| Bạn làm gì | Giới thiệu người dùng mới | Nạp tiền, tự đặt giá, bán lại |
| Cần vốn | Không | Có (nạp tiền vào ví) |
| Kiểm soát giá | Không | Có — tự quyết giá bán |
| Thương hiệu | Dùng thương hiệu Vilao | Có **white-label** |
| Hình thức bán | Link giới thiệu | Bán key, bán lẻ cho người dùng cuối |
| Rủi ro | Thấp, gần như bằng 0 chi phí | Tồn kho/doanh thu phụ thuộc bạn |

Vilao có nêu một **ví dụ minh hoạ của chính họ** về reseller: bán `1.300.000₫` từ chi phí `1.000.000₫`, tương đương biên lợi nhuận **23,1%**. Đây chỉ là ví dụ của họ, không phải cam kết kết quả — biên lợi nhuận thực tế do giá bạn đặt và tệp khách của bạn quyết định. Xem [trang reseller](https://vilao.ai/vi/reseller).

Chọn nhanh:

* **Có tệp người đọc, không muốn quản lý vận hành** → Affiliate.
* **Có khách hàng doanh nghiệp, muốn gắn thương hiệu riêng** → Reseller.

### **FAQ** <a href="#user-content-faq" id="user-content-faq"></a>

**1. Có phải trả phí thuê bao không?**
Không. Vilao tính phí **theo token** hoặc **theo request** tuỳ model, không có phí thuê bao.

**2. Tôi đã có app dùng OpenAI SDK, sửa bao nhiêu dòng?**
Hai dòng: `baseURL` (thành `https://<endpoint>/v1`) và `apiKey`. Model ID cần đổi sang model đã subscribe.

**3. Vì sao gọi đúng key mà vẫn 403?**
Vì model chưa được subscribe **trong chính key đó**. Vào Marketplace subscribe model cho key đang dùng.

**4. Nếu số dư về 0 thì sao?**
Request bị chặn ngay tại cổng Vilao (`402`), không tới provider. Không có chuyện "âm ví" rồi bị tính sau.

**5. Một model có nhiều provider thì chọn thế nào?**
Dùng **model alias** để gom các subscription cùng model: alias cho phép failover, load balancing và chọn provider rẻ nhất. Lưu ý alias **phân biệt chữ hoa/chữ thường**.

### **Kết luận** <a href="#user-content-ket-luan" id="user-content-ket-luan"></a>

Vilao AI giải đúng bài toán của người làm sản phẩm AI: một API tương thích OpenAI cho 300+ model, trả tiền theo mức dùng thật, đổi model mà không phải viết lại code. Còn với người viết nội dung kỹ thuật, chương trình affiliate là cách biến những bài hướng dẫn bạn vẫn viết thành nguồn thu nhập — miễn là bạn viết thật, nêu cả giới hạn, và kiểm tra điều kiện trong Console trước khi hứa với người đọc.

> 🚀 **Đăng ký Vilao AI qua link giới thiệu:** [**https://vilao.ai/r/REFLPJNg0rM**](https://vilao.ai/r/REFLPJNg0rM)\
> Sau khi đăng nhập, mở Console và tìm mục **Affiliate/Referral** (thường trong nhóm tài khoản hoặc thanh toán) để lấy link của bạn và xem mức hoa hồng, điều kiện chi trả cụ thể.

Cần hỗ trợ: `support@vilao.vn` hoặc community Zalo (link trên site).

**Tài liệu tham khảo:**

* [Vilao AI — trang chủ (tiếng Việt)](https://vilao.ai/vi)
* [Giới thiệu nền tảng](https://vilao.ai/vi/docs/introduction)
* [Quickstart](https://vilao.ai/vi/docs/quickstart)
* [API Reference](https://vilao.ai/vi/docs/api-reference)
* [Quản lý API Keys](https://vilao.ai/vi/docs/api-keys)
* [Danh sách models & giá](https://vilao.ai/vi/docs/models)
* [Chương trình Reseller](https://vilao.ai/vi/reseller)

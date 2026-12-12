---
description: >-
  Vilao AI: bảng giá thực tế theo từng provider (₫/1M token), cách chọn nơi rẻ
  mà vẫn ổn định, và các bước đăng ký dùng thử qua link giới thiệu.
cover: >-
  https://raw.githubusercontent.com/nqdev-storage/s3-001/main/gitbook/blogs/cong-nghe/affiliate/vilao-affiliate-001.png
coverY: 0
---

# Vilao AI: bảng giá thực tế theo provider và cách bắt đầu

Cùng một model `claude-sonnet-4-6`, có provider bán **4.500₫/1M token**, có nơi báo **25₫/request**. Cùng một `deepseek-v4.1-flash`, chỗ rẻ nhất **308₫**, chỗ đắt nhất **1.250₫** — chênh gấp 4 lần. Đó không phải lỗi hiển thị: **Vilao AI** là chợ mô hình AI, nơi nhiều nhà cung cấp độc lập cùng bán một model với giá và độ ổn định khác nhau.

Bài này không hướng dẫn code (đã có bài riêng, link ở cuối). Bài này trả lời ba câu hỏi thực tế: **giá đang là bao nhiêu**, **nên chọn provider nào**, và **đăng ký bắt đầu từ đâu**.

> *Disclosure: bài viết chứa link giới thiệu (affiliate) của Vilao AI. Nếu bạn đăng ký qua link đó, người viết có thể nhận hoa hồng từ Vilao AI. Bạn **không phải trả thêm khoản nào** — giá dịch vụ giữ nguyên như khi đăng ký trực tiếp.*

## 1. Tổng quan dịch vụ <a href="#tong-quan" id="tong-quan"></a>

Vilao AI là **AI Models Marketplace** — chợ mô hình AI theo mô hình P2P. Thay vì mở tài khoản riêng cho từng hãng, bạn nạp tiền vào một ví và gọi **300+ model** (Claude, GPT, Gemini, DeepSeek, Qwen, Kimi…) qua **một API duy nhất tương thích OpenAI**.

Ba đặc điểm định hình toàn bộ cách nó tính tiền:

* **Không phí thuê bao** — trả theo lượng token hoặc theo request thực tế đã dùng.
* **Provider là bên thứ ba** — mỗi model có thể có 3, 5, 10 provider cùng bán; bạn chọn nơi rẻ, nhanh hoặc ổn định nhất.
* **Giá thay đổi theo thời điểm** — provider tự đặt giá, nên bảng giá hôm nay không phải bảng giá tháng sau.

<figure><img src="https://raw.githubusercontent.com/nqdev-storage/s3-001/main/gitbook/blogs/cong-nghe/affiliate/vilao-affiliate-001.png" alt="Vilao AI - AI Models Marketplace cho developer" width="720"><figcaption><p>Vilao AI — một API cho nhiều dòng model, tính phí theo mức dùng thực tế. Ảnh: vilao.ai</p></figcaption></figure>

👉 Đăng ký qua link giới thiệu: [**https://vilao.ai/r/REFLPJNg0rM**](https://vilao.ai/r/REFLPJNg0rM)

## 2. Bảng giá thực tế: cùng model, chênh tới 4 lần <a href="#bang-gia" id="bang-gia"></a>

Số dưới đây lấy trực tiếp từ trang model của vilao.ai ngày **30/11/2026**, đơn vị **₫/1M token** (trừ dòng ghi *per-request*). Site có bộ đổi ngôn ngữ và tiền tệ, nên bạn có thể xem lại bằng USD nếu muốn đối chiếu.

{% tabs %}
{% tab title="Claude (Anthropic)" %}
| Model | Provider | Vào | Ra | Thành công | Số request |
|---|---|---|---|---|---|
| `claude-sonnet-4-6` | Claude Code (`occ`) | 4.500₫ | 22.500₫ | 99,0% | 738.800 |
| `claude-sonnet-4-6` | JetNight (`jet`) | 25₫/request | — | 99,3% | 15.083 |
| `claude-opus-4-6` | Claude Code (`occ`) | 7.500₫ | 37.500₫ | 99,1% | 278.244 |
| `claude-haiku-4-5` | Hana Gateway (`hana`) | 15₫/request | — | 82,3% | 24.386 |
| `claude-haiku-4-5` | Butterfly AI Proxy (`bfly`) | 140₫ | 700₫ | 51,5% | 194 |
{% endtab %}
{% tab title="DeepSeek" %}
| Model | Provider | Vào | Ra | Thành công | Số request |
|---|---|---|---|---|---|
| `deepseek-v4.1-flash` | Multi-model API (`gsj`) | 308₫ | 1.232₫ | 99,6% | 19.219 |
| `deepseek-v4.1-flash` | Chipu (`chib`) | 405₫ | 1.620₫ | 99,8% | 13,1 triệu |
| `deepseek-v4.1-flash` | NexAI (`nexa`) | 1.250₫ | 5.000₫ | 95,8% | 35.193 |
| `deepseek-v4.1-flash-1017` | Chipu Req (`creq`) | 15₫/request | — | 99,7% | 4,1 triệu |
{% endtab %}
{% tab title="GPT · Gemini · Kimi" %}
| Model | Provider | Vào | Ra | Thành công | Số request |
|---|---|---|---|---|---|
| `gpt-6.2-sol` | Vilao GPT (`vgpt`) | 2.000₫ | 12.000₫ | 98,8% | 44.694 |
| `gemini-3.8-flash` | gemini (`gem`) | 400₫ | 400₫ | 68,9% | 1,36 triệu |
| `gemini-3.8-flash` | Augment Code (`acc`) | 550₫ | 1.200₫ | 95,2% | 1,94 triệu |
| `gemini-3.8-flash` | Multi-model API (`gsj`) | 3.807₫ | 9.657₫ | 95,3% | 2.300 |
| `kimi-k3` | superup (`spd`) | 500₫ | 800₫ | 96,1% | 23.517 |
{% endtab %}
{% endtabs %}

Trang **Models** là nơi tra cứu trước khi nạp tiền: mỗi model kèm số seller đang bán và biểu đồ giá input/output trên 1M token.

<figure><img src="https://raw.githubusercontent.com/nqdev-storage/s3-001/main/gitbook/blogs/cong-nghe/affiliate/vilao-affiliate-002.png" alt="Vilao AI - trang Models so sánh giá theo 1M token" width="720"><figcaption><p>Mỗi model hiển thị số seller và biểu đồ giá input/output trên 1M token. Ảnh: vilao.ai</p></figcaption></figure>

{% hint style="info" %}
Giá do **provider tự đặt**, không phải giá niêm yết của hãng model. Con số rẻ nhất hôm nay có thể biến mất ngày mai khi provider đó hết công suất hoặc đổi giá — luôn xem lại trang model trước khi lên ngân sách.
{% endhint %}

## 3. Chọn provider: đọc tỷ lệ thành công trước, đọc giá sau <a href="#chon-provider" id="chon-provider"></a>

Bảng giá ở trên cho thấy một cái bẫy rõ ràng: **rẻ nhất chưa chắc là rẻ nhất**.

* `claude-haiku-4-5` của Butterfly AI Proxy chỉ **140₫/1M input** — nhưng tỷ lệ thành công **51,5%** trên vỏn vẹn 194 request. Gần một nửa request lỗi, retry hai lần là chi phí thực tế gấp đôi, chưa kể thời gian chờ.
* `gemini-3.8-flash` của provider `gem` báo **400₫/400₫** (rẻ nhất nhóm) nhưng tỷ lệ thành công **68,9%**. Cùng model đó, Augment Code đắt hơn chút nhưng giữ **95,2%** trên gần 2 triệu request — con số đáng tin hơn nhiều.
* `deepseek-v4.1-flash` của Chipu có **13,1 triệu request** với 99,8% thành công: mức giá 405₫ đi kèm mẫu dữ liệu lớn, phù hợp làm lựa chọn mặc định.

**Per-request hay per-token?** Tác vụ phân loại, trích xuất field, router — prompt rất ngắn — dạng per-request (`creq` 15₫, `jet` 25₫, `hana` 15₫) thường rẻ hơn nhiều so với tính theo token. Ngược lại, prompt dài và sinh nội dung dài thì per-token lại lợi hơn.

Vilao có sẵn công cụ **Check Model**: nhập base URL và API key, nó fetch danh sách model rồi cho model vẽ SVG để so sánh trực quan chất lượng và độ trễ giữa các nguồn — hữu ích khi phân vân giữa hai provider cùng giá.

<figure><img src="https://raw.githubusercontent.com/nqdev-storage/s3-001/main/gitbook/blogs/cong-nghe/affiliate/vilao-affiliate-003.png" alt="Vilao AI - công cụ Check Model kiểm tra chất lượng model" width="720"><figcaption><p>Check Model: cùng một prompt, so sánh kết quả và latency giữa các provider. Ảnh: vilao.ai</p></figcaption></figure>

## 4. Vilao AI phù hợp với ai <a href="#phu-hop" id="phu-hop"></a>

| Bạn là | Có phù hợp không | Vì sao |
|---|---|---|
| Dev làm side project, tool nội bộ | ✅ Rất phù hợp | Không phí thuê bao, nạp ít tiền vẫn chạy được nhiều model |
| Team nhỏ, agency cần so sánh model trước khi chốt | ✅ Phù hợp | Một API, đổi model bằng một dòng `model:`; mỗi job chọn provider rẻ/ổn định khác nhau |
| Người dạy học, viết nội dung kỹ thuật | ✅ Phù hợp | Demo nhiều model mà không mở nhiều tài khoản |
| Cần cam kết SLA bằng hợp đồng cho hệ thống lớn | ⚠️ Cân nhắc | Bản chất là chợ nhiều provider; xem trang Enterprise và trao đổi trực tiếp trước |

Điểm khiến nhóm trên dễ bắt đầu: **rào cản kỹ thuật thấp**. API tương thích OpenAI, app đang dùng SDK OpenAI chỉ cần đổi `baseURL` và `apiKey` là chạy.

## 5. Đăng ký và dùng thử trong vài phút <a href="#dang-ky" id="dang-ky"></a>

1. **Tạo tài khoản** qua [link giới thiệu](https://vilao.ai/r/REFLPJNg0rM).
2. **Nạp ví** một khoản nhỏ — không có gói tháng tối thiểu, số dư chỉ trừ khi bạn thực sự gọi model.
3. **Tạo API key** trong Console (dạng `sk-...`), chọn routing strategy: `round-robin`, `fallback` hoặc `cheapest`.
4. **Subscribe model** trong Marketplace — bước này bắt buộc, thiếu là lỗi `403` dù key đúng và tiền vẫn còn.
5. **Copy endpoint** hiển thị cho key của bạn, ghép thành `https://<endpoint>/v1` rồi gọi như API OpenAI bình thường.

> 💡 Muốn bắt đầu rẻ: chọn `deepseek-v4.1-flash` (405₫/1M input, 99,8% thành công) để test luồng, sau đó mới nâng lên `claude-sonnet-4-6` cho phần cần chất lượng cao.

## 6. Ba điều cần biết trước khi nạp tiền <a href="#luu-y" id="luu-y"></a>

**Một, model phải subscribe trong đúng API key đang dùng.** Không phải subscribe một lần cho cả tài khoản. Đây là lỗi `403` phổ biến nhất với người mới.

**Tính cả chi phí tối thiểu mỗi request.** Với provider có minimum per request, một prompt rất ngắn vẫn bị tính mức sàn. Đánh giá chi phí chỉ bằng giá /1M token sẽ sai.

**Số dư về 0 là request bị chặn ngay** tại cổng Vilao (`402`), không tới provider — không có chuyện âm ví rồi bị tính sau. Nếu chạy production, hãy đặt nhắc nạp tiền trước khi ví cạn.

{% hint style="warning" %}
**Về mức hoa hồng affiliate:** Vilao AI không công bố công khai tỷ lệ hoa hồng, thời gian ghi nhận (cookie window) hay ngưỡng chi trả trên trang chủ. Các thông tin này nằm trong mục **Affiliate / Referral** của Console sau khi bạn đăng nhập. Bài viết này cố ý **không nêu con số cụ thể** để tránh sai lệch — hãy tự kiểm tra trong Console trước khi cam kết với người đọc của bạn.
{% endhint %}

Nếu bạn cần phần kỹ thuật chi tiết — code mẫu Node.js/cURL, bảng endpoint, mã lỗi HTTP đầy đủ và so sánh Affiliate với Reseller — xem bài [Giới thiệu Affiliate Vilao AI: kiếm tiền cùng API AI đa mô hình](../general-knowledge/ai/ai-platforms/gioi-thieu-affiliate-vilao-ai-kiem-tien-cung-api-ai-da-mo-hinh.md).

## 7. Kết luận <a href="#ket-luan" id="ket-luan"></a>

Giá trị thật của Vilao AI không nằm ở một bảng giá duy nhất, mà ở chỗ **bạn được chọn**: cùng một model, có thể mua với giá thấp nhất khi cần tiết kiệm, hoặc trả thêm chút để lấy provider có tỷ lệ thành công 99% khi cần ổn định. Với người làm sản phẩm, đó là quyền kiểm soát chi phí mà API độc quyền không cho.

Điều cần nhớ: **luôn đọc cột tỷ lệ thành công trước cột giá**, và kiểm tra lại bảng giá trước mỗi lần lên ngân sách — vì đây là chợ, giá do người bán quyết.

> 🚀 **Bắt đầu với Vilao AI:** [**https://vilao.ai/r/REFLPJNg0rM**](https://vilao.ai/r/REFLPJNg0rM)\
> Sau khi đăng nhập, mở Console để tạo API key, subscribe model và xem mục Affiliate/Referral nếu bạn muốn giới thiệu lại nền tảng.

**Nguồn tham khảo:**

* [Danh sách model & giá](https://vilao.ai/vi/models)
* [Danh sách provider, uptime và đánh giá](https://vilao.ai/vi/providers)
* [Bảng xếp hạng 24h](https://vilao.ai/vi/ranking)
* [Công cụ Check Model](https://vilao.ai/vi/check-model)
* [Chương trình Reseller (white-label)](https://vilao.ai/vi/reseller)
* [Tài liệu API](https://vilao.ai/vi/docs/introduction)

*Số liệu giá và tỷ lệ thành công trong bài được lấy từ trang model của vilao.ai ngày 30/11/2026 và có thể thay đổi theo thời điểm.*

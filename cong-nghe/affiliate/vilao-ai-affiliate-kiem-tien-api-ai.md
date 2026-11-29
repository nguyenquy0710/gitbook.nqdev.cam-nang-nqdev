---
description: >-
  Vilao AI affiliate: cách lấy link giới thiệu, cơ chế ghi nhận, bảng giá model
  tham khảo và kinh nghiệm viết nội dung giới thiệu API AI thực sự chuyển đổi.
cover: >-
  https://raw.githubusercontent.com/nqdev-storage/s3-001/main/gitbook/blogs/cong-nghe/affiliate/vilao-affiliate-001.png
coverY: 0
---

# Vilao AI: Chương trình Affiliate và cách kiếm tiền cùng API AI đa mô hình

Thị trường API AI đang ở giai đoạn mà người dùng không thiếu lựa chọn, chỉ thiếu **người chỉ đường**. Mỗi tuần có model mới, mỗi model có vài provider bán với giá khác nhau, mỗi provider một kiểu tính phí. Dev mất hàng giờ chỉ để trả lời một câu: "dự án này nên gọi model nào cho rẻ mà vẫn đủ tốt?"

Đó chính là khoảng trống mà chương trình affiliate của **Vilao AI** khai thác — và cũng là lý do nó phù hợp với người viết nội dung kỹ thuật hơn những chương trình tiếp thị sản phẩm tiêu dùng.

> *Disclosure: bài viết chứa link giới thiệu (affiliate) của Vilao AI. Nếu bạn đăng ký qua link đó, người viết có thể nhận hoa hồng từ Vilao AI. Giá bạn trả cho Vilao **không thay đổi** so với đăng ký trực tiếp.*

## 1. Vilao AI làm gì <a href="#tong-quan" id="tong-quan"></a>

<figure><img src="https://raw.githubusercontent.com/nqdev-storage/s3-001/main/gitbook/blogs/cong-nghe/affiliate/vilao-affiliate-001.png" alt="Vilao AI - AI Models Marketplace cho mọi developer" width="720"><figcaption><p>Vilao AI định vị là chợ model AI: một API, nhiều dòng model từ OpenAI, Anthropic, Google, DeepSeek, Qwen, Kimi. Ảnh: vilao.ai</p></figcaption></figure>

Vilao AI là **LLM API marketplace** theo mô hình P2P: các nhà cung cấp độc lập đăng bán năng lực model của mình, người dùng cuối gọi qua một cổng API duy nhất.

* **300+ model qua một API** — tương thích OpenAI, thêm Anthropic và Gemini ở endpoint riêng.
* **Không phí thuê bao** — chỉ trả cho lượng token hoặc số request thực tế.
* **Provider cạnh tranh giá** — cùng một model có thể có nhiều seller, giá khác nhau.
* **Model alias** — gom nhiều subscription cùng model vào một tên để failover, load balancing, chọn giá rẻ nhất.

Điểm khiến nó dễ bán hơn nhiều nền tảng khác: **rào cản tích hợp gần bằng không**. Vì tương thích OpenAI, người đọc chỉ đổi `baseURL` và `apiKey` là chạy — không phải học SDK mới, không phải refactor.

👉 Đăng ký qua link giới thiệu: [**https://vilao.ai/r/REFLPJNg0rM**](https://vilao.ai/r/REFLPJNg0rM)

## 2. Chương trình affiliate hoạt động thế nào <a href="#co-che" id="co-che"></a>

### Lấy link giới thiệu

1. Đăng ký tài khoản Vilao AI.
2. Mở **Console** → tìm mục **Affiliate / Referral** (thường nằm trong nhóm tài khoản hoặc thanh toán).
3. Sao chép link của bạn — dạng `https://vilao.ai/r/<mã>`.
4. Gắn link vào nội dung bạn xuất bản.

<!-- TODO: xác nhận lại tên menu Affiliate trong Console sau khi đăng nhập, hiện chưa kiểm chứng được -->

### Cách ghi nhận

Link mang mã định danh của bạn. Người đọc truy cập qua link rồi đăng ký thì tài khoản đó gắn với mã của bạn. Phần phát sinh hoa hồng đến từ **các lần nạp tiền sau đó** của tài khoản ấy — nên nội dung nên nhắm tới người sẽ dùng lâu dài, không phải người thử một lần rồi bỏ.

> 👉 Link giới thiệu của người viết: [**https://vilao.ai/r/REFLPJNg0rM**](https://vilao.ai/r/REFLPJNg0rM)

### Mức hoa hồng và điều kiện chi trả

{% hint style="warning" %}
Vilao AI **không công bố** mức hoa hồng, thời gian giữ cookie, ngưỡng rút tiền hay chu kỳ thanh toán trên trang công khai. Toàn bộ số liệu này nằm trong **Console → Affiliate/Referral** sau khi bạn đăng nhập.

Đừng hứa con số cụ thể với người đọc trước khi tự mình mở Console kiểm tra.
{% endhint %}

<!-- TODO: bổ sung số liệu hoa hồng thực tế từ Console sau khi đăng nhập -->

## 3. Vì sao affiliate AI dễ chuyển đổi hơn affiliate thường <a href="#vi-sao" id="vi-sao"></a>

Người mua API AI là dev, và dev có một đặc điểm: **họ đọc trước khi trả tiền**. Nội dung affiliate hiệu quả ở đây không phải bài ca ngợi, mà là bài chứng minh.

| Nội dung | Vì sao chuyển đổi |
|---|---|
| So sánh chi phí giữa các model cho cùng tác vụ | Người đọc đang cần đúng quyết định này |
| Hướng dẫn tích hợp gắn sản phẩm cụ thể | Có sẵn code, chạy được ngay |
| Bài tối ưu chi phí (`cheapest`, per-request, alias) | Vấn đề dev chủ động tìm kiếm |
| Case study lỗi thật (403, 402) và cách sửa | Khó copy, độ tin cậy cao |

Ngược lại, ba kiểu nội dung gần như không hiệu quả: liệt kê tính năng, khoe ưu đãi không kiểm chứng được, và nhồi link khắp bài.

## 4. Bảng giá tham khảo để viết nội dung có số <a href="#bang-gia" id="bang-gia"></a>

Muốn bài viết thuyết phục, bạn cần số. Dưới đây là giá lấy từ trang model của Vilao **tại thời điểm 11/2026**, đơn vị **USD / 1M token** (trừ dòng ghi rõ per-request).

{% tabs %}
{% tab title="Tính theo token" %}
| Model | Context | Giá vào /1M | Giá ra /1M | Ghi chú |
|---|---|---|---|---|
| `claude-sonnet-4-6` | 200K | $0.126 | $0.63 | Đang -30% (gốc $0.18 / $0.90), min $0.0004/request |
| `claude-opus-4-6` | 1.0M | $0.21 | $1.05 | Đang -30%, min $0.0004/request |
| `claude-haiku-4-5` | 200K | $0.042 | $0.21 | Đang -30%, min $0.0002/request |
| `deepseek-v4.1-flash` | 1.0M | $0.012 | $0.049 | Provider `chib`, min $0.00012/request |
{% endtab %}
{% tab title="Tính theo request" %}
| Model | Context | Giá | Ghi chú |
|---|---|---|---|
| `deepseek-v4.1-flash-1017` | 1.0M | $0.0004 / request | Provider `dcs`, thành công 99.7% |
| `kimi-k3` | — | $0.0016 / request | Provider `spd` |
{% endtab %}
{% endtabs %}

<figure><img src="https://raw.githubusercontent.com/nqdev-storage/s3-001/main/gitbook/blogs/cong-nghe/affiliate/vilao-affiliate-002.png" alt="Vilao AI - so sánh giá model theo 1M token và số seller" width="720"><figcaption><p>Trang Models hiển thị số seller và biểu đồ giá input/output trên 1M token — nguồn số liệu để bạn viết bài so sánh. Ảnh: vilao.ai</p></figcaption></figure>

**Hai kiểu tính phí, đừng lẫn:**

* **Per-token** — tính theo input/output thực tế. Prompt dài tốn hơn. Hợp với tải không đều.
* **Per-request** — giá cố định mỗi lần gọi. Rất lợi khi prompt ngắn nhưng gọi nhiều (phân loại, router, trích field).

> Nhiều model có **minimum per request**. Một prompt vài chục token vẫn bị tính mức tối thiểu — đánh giá chi phí chỉ bằng giá /1M token là sai.

## 5. Đối tượng phù hợp với chương trình này <a href="#doi-tuong" id="doi-tuong"></a>

* **Developer đang chạy sản phẩm có AI** — đã có blog, repo, tool nội bộ; chèn link vào README và bài hướng dẫn là tự nhiên nhất.
* **Agency / team outsource** — khách hỏi "dùng model nào rẻ", bạn giới thiệu nền tảng mình đang chạy thật kèm cấu hình mẫu.
* **Người viết nội dung kỹ thuật** — bài so sánh model, đánh giá chi phí, hướng dẫn tích hợp đều là nội dung có ý định mua cao.
* **Người dạy học / mentor** — học viên cần một nơi gọi nhiều model mà không phải mở 5 tài khoản.

Không phù hợp nếu bạn chỉ muốn đăng link hàng loạt mà không viết nội dung — dev phát hiện rất nhanh và tỉ lệ chuyển đổi gần như bằng không.

## 6. Ba bước bắt đầu (dành cho người đọc của bạn) <a href="#bat-dau" id="bat-dau"></a>

Nếu bạn viết bài hướng dẫn, đây là luồng ngắn nhất để đưa vào:

1. **Đăng ký** qua link giới thiệu → nhận API key dạng `sk-...`.
2. **Subscribe model** trong Marketplace cho đúng key đang dùng. Chưa subscribe thì request trả **403**, dù key hợp lệ và ví còn tiền.
3. **Gọi API** bằng SDK sẵn có, chỉ đổi `baseURL` thành `https://<endpoint>/v1` (endpoint thật hiển thị trong Console sau khi subscribe).

{% hint style="info" %}
`<endpoint>` **không phải domain cố định**. Luôn copy từ trang quản lý key — đừng hard-code domain suy đoán vào code mẫu, người đọc copy về sẽ lỗi ngay.
{% endhint %}

<figure><img src="https://raw.githubusercontent.com/nqdev-storage/s3-001/main/gitbook/blogs/cong-nghe/affiliate/vilao-affiliate-003.png" alt="Vilao AI - Check Model, kiểm tra base URL và API key" width="720"><figcaption><p>Trang Check Model cho phép nhập base URL và API key để kiểm tra kết nối trước khi viết hướng dẫn. Ảnh: vilao.ai</p></figcaption></figure>

## 7. Affiliate hay Reseller — chọn cái nào <a href="#affiliate-vs-reseller" id="affiliate-vs-reseller"></a>

Vilao AI có **hai chương trình khác nhau**, đừng lẫn khi viết bài:

| Tiêu chí | Affiliate | Reseller |
|---|---|---|
| Bạn làm gì | Giới thiệu người dùng mới | Nạp ví, tự đặt giá, bán lại |
| Cần vốn | Không | Có |
| Kiểm soát giá bán | Không | Có — tự quyết |
| Thương hiệu | Dùng thương hiệu Vilao | **White-label**, tên miền con riêng |
| Công cụ | Link giới thiệu | Tạo key hàng loạt, code đổi, API tự động, web bán lẻ |
| Rủi ro | Thấp | Doanh thu phụ thuộc tệp khách của bạn |

Chương trình reseller có các tính năng đáng chú ý: bán key hoặc code đổi, trang tra cứu mức dùng mang thương hiệu riêng, tạo key hàng loạt qua API, và tuỳ chọn để khách tự nạp tiền. Vilao có nêu **ví dụ minh hoạ của chính họ**: bán `1.300.000₫` từ chi phí `1.000.000₫`, biên **23,1%** — đây là ví dụ, không phải cam kết kết quả.

Chọn nhanh: có tệp người đọc và không muốn vận hành → **Affiliate**. Có khách doanh nghiệp, muốn gắn thương hiệu riêng → **Reseller**.

## 8. Kinh nghiệm viết bài affiliate cho nền tảng API <a href="#kinh-nghiem" id="kinh-nghiem"></a>

* **Nêu cả giới hạn.** Phải subscribe model, không hỗ trợ `?key=`, có minimum per request. Dev tin bài có nêu điểm trừ hơn bài chỉ khen.
* **Đưa số thật kèm mốc thời gian.** Ghi rõ "tại 11/2026" — giá API đổi liên tục, thiếu mốc là thiếu trung thực.
* **Ba điểm chèn link là đủ.** Giới thiệu → cơ chế → CTA. Nhiều hơn sẽ phản tác dụng.
* **Disclosure đặt gần đầu bài**, không giấu cuối trang.
* **Đừng hứa con số hoa hồng** khi chưa mở Console xem. Một con số sai làm mất uy tín toàn bộ nội dung của bạn.

<figure><img src="https://raw.githubusercontent.com/nqdev-storage/s3-001/main/gitbook/blogs/cong-nghe/affiliate/vilao-affiliate-004.png" alt="Vilao AI - bảng xếp hạng model theo lượt dùng" width="720"><figcaption><p>Bảng xếp hạng model và provider theo lượt dùng — gợi ý chọn model nào để demo trong bài viết. Ảnh: vilao.ai</p></figcaption></figure>

## 9. Kết luận <a href="#ket-luan" id="ket-luan"></a>

Vilao AI phù hợp với người viết nội dung kỹ thuật vì ba lý do thực dụng: rào cản tích hợp thấp (đổi `baseURL` là xong), có số liệu công khai để viết bài so sánh, và tồn tại song song hai chương trình để chọn hướng phù hợp với tệp người đọc của bạn.

Điều cần nhớ: affiliate chỉ là phần thưởng cho nội dung tốt, không thay thế được nội dung tốt.

> 🚀 **Đăng ký Vilao AI qua link giới thiệu:** [**https://vilao.ai/r/REFLPJNg0rM**](https://vilao.ai/r/REFLPJNg0rM)\
> Sau khi đăng nhập, mở Console và tìm mục **Affiliate/Referral** để lấy link của bạn, đồng thời xem mức hoa hồng và điều kiện chi trả cụ thể.

Cần hỗ trợ: `support@vilao.vn` hoặc community Zalo (link trên site).

<!-- TODO: upload ảnh dashboard affiliate trong Console (cần đăng nhập mới chụp được) -->

**Tài liệu tham khảo:**

* [Vilao AI — trang chủ tiếng Việt](https://vilao.ai/vi)
* [Models & Marketplace — hướng dẫn](https://vilao.ai/vi/docs/models)
* [API Reference](https://vilao.ai/vi/docs/api-reference)
* [Chương trình Reseller](https://vilao.ai/vi/reseller)
* [Bài kỹ thuật: tích hợp Vilao AI trong 5 phút](../general-knowledge/ai/ai-platforms/gioi-thieu-affiliate-vilao-ai-kiem-tien-cung-api-ai-da-mo-hinh.md)

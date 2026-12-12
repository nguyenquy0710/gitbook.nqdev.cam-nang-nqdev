---
description: >-
  GitHub CLI 2.106.0 vá 7 lỗ hổng escape sequence và Codespace jupyter, đổi gh
  auth logout sang thu hồi OAuth token. Kèm checklist nâng cấp.
---

# GitHub CLI 2.106: bảy lỗ hổng terminal và thay đổi quan trọng của `gh auth logout`

Ngày **25/11/2026**, GitHub phát hành `gh` **v2.106.0** với 7 bản vá bảo mật, một thay đổi hành vi ở `gh auth logout` và vài sửa lỗi nhỏ. Điểm đáng chú ý: **cả 7 lỗi đều được gắn mức Low và không có CVE riêng** — chúng chỉ tồn tại trong release notes và advisory nội bộ của repo `cli/cli`, nên nếu bạn chỉ theo dõi feed CVE thì sẽ bỏ lỡ hoàn toàn.

Bài này đi qua từng nhóm lỗi, giải thích cơ chế để hiểu vì sao chúng nguy hiểm, rồi tới phần thay đổi hành vi và checklist nâng cấp.

## Vì sao bản vá này đáng đọc

Ba lý do:

* **Bề mặt ảnh hưởng rộng:** `gh api`, `gh repo read-file`, `gh release download`, `gh pr diff`, `gh gist view` — những lệnh dùng hằng ngày trong script CI và trong agent.
* **Không có CVE:** mức Low + không gán CVE nghĩa là scanner dependency và feed bảo mật phổ biến sẽ không báo. Việc nâng cấp phụ thuộc vào bạn.
* **Có thay đổi hành vi:** `gh auth logout` giờ gọi mạng để thu hồi token. Ai đang dựa vào việc logout "chỉ xoá local" sẽ thấy khác.

## Bảy lỗ hổng trong v2.106.0

Tất cả đều được vá ở `v2.106.0`, severity **Low**.

| # | Thành phần bị ảnh hưởng | Mã advisory | Phiên bản bị ảnh hưởng | CVSS |
|---|---|---|---|---|
| 1 | `gh repo read-file`, `gh api`, `gh release download -`, `gh gist view`, `gh pr diff` | GHSA-45h6-2fh4-pr93 | `<= v2.105.0` | 2.3 |
| 2 | Log HTTP verbose và API-debug (`--verbose`, `GH_DEBUG=api`) | GHSA-4946-22jg-pg7m | `>= v2.97.0, <= v2.105.0` | 2.3 |
| 3 | `gh codespace ports` (nhãn port) | GHSA-5v78-vjjq-j2fj | `<= v2.105.0` | 2.1 |
| 4 | `gh agent-task view --log` (tên và tham số tool-call) | GHSA-3j6c-526c-w465 | `<= v2.105.0` | 2.3 |
| 5 | `gh skill update` (cài skill từ repo trùng tên) | GHSA-q2rq-2r2v-2jm5 | `>= v2.90.0, <= v2.105.0` | 2.3 |
| 6 | `gh skill install`, `gh skill search` | GHSA-mjfw-qpmw-c8p9 | `<= v2.105.0` | 2.3 |
| 7 | `gh codespace jupyter` (loopback origin) | GHSA-mrhx-xw2w-4289 | `>= v2.10.0, < v2.106.0` | 2.0 |

## Nhóm 1: escape sequence chưa bị chặn hết (5 lỗi)

Đây là nhóm lớn nhất và cùng một gốc: `gh` có cơ chế từ chối in nội dung chứa **terminal escape sequence**, trừ khi người dùng truyền `--allow-escape-sequences`. Cơ chế đó chỉ nhận diện ký tự escape 7-bit (`ESC`, `\x1b`), nên nội dung dùng **C1 control character** (Unicode `U+0080`–`U+009F`, mã hoá UTF-8) đi qua mà không bị chặn.

Vấn đề không phải lý thuyết: nhiều terminal emulator — nhóm dựng trên VTE như GNOME Terminal — xử lý dạng UTF-8 của C1 **y như** chuỗi bắt đầu bằng `ESC`. Kẻ tấn công chỉ cần publish một file, release asset, gist hoặc pull request; nạn nhân đọc bằng `gh` là đủ.

Hậu quả theo advisory: đổi màu hoặc che nội dung, di chuyển con trỏ để ghi đè text, đổi tiêu đề cửa sổ. Các chuỗi khác thì phụ thuộc terminal — đây là lý do lỗi chỉ được xếp Low dù vector là Network.

Năm đường bị ảnh hưởng, mỗi đường là một advisory riêng:

* **Đường kiểm tra chung (`GHSA-45h6-2fh4-pr93`):** `gh repo read-file`, `gh api` với response không phải JSON, `gh release download --output -`, `gh gist view` với file quá lớn, và `gh pr diff` khi output không phải terminal (ví dụ pipe sang chương trình khác).
* **Log verbose (`GHSA-4946-22jg-pg7m`):** khi bật `gh api --verbose` hoặc `GH_DEBUG=api`, `gh` để HTTP logger in body thay vì tự in, và bước kiểm tra bị bỏ qua. Logger in body `text/*` mà không trung hoà ký tự điều khiển.
* **`gh codespace ports` (`GHSA-5v78-vjjq-j2fj`):** nhãn port do Codespace báo về được in nguyên văn.
* **`gh agent-task view --log` (`GHSA-3j6c-526c-w465`):** tên và tham số tool-call do agent sinh ra được in nguyên văn.
* **`gh skill install` / `gh skill search` (`GHSA-mjfw-qpmw-c8p9`):** metadata skill lấy từ frontmatter `SKILL.md` của repo từ xa, tức chủ repo kiểm soát nội dung; YAML cho phép biểu diễn ký tự điều khiển trong chuỗi có quote.

{% hint style="info" %}
Cả `GHSA-4946` và `GHSA-mjfw` đều dẫn chiếu **CVE-2026-64654** — bản vá trước đó cho cùng lớp lỗi ở các lệnh khác. Nói cách khác: đây là các đường mà bản vá cũ bỏ sót, không phải một CVE mới. Đừng tìm CVE cho v2.106.0, sẽ không thấy.
{% endhint %}

Cách xử lý từ phía người dùng:

{% code title="Kiểm tra và nâng cấp" overflow="wrap" %}
```bash
# Xem phiên bản hiện tại
gh --version

# Nâng cấp (chọn theo môi trường)
brew upgrade gh
sudo apt update && sudo apt install --only-upgrade gh
winget upgrade GitHub.cli
```
{% endcode %}

Sau khi lên 2.106.0, các lệnh trên sẽ **từ chối** in nội dung chứa C1 control character, đúng như hành vi đã có với ký tự `ESC`. Nếu quy trình của bạn thật sự cần in nội dung như vậy, phải truyền `--allow-escape-sequences` — và chỉ nên làm với nguồn tin cậy.

## Nhóm 2: `gh skill update` bị chiếm tên repo (`GHSA-q2rq-2r2v-2jm5`)

Đây là lỗi thú vị nhất về mặt thiết kế. `gh skill install` ghi lại **URL, ref, tree và path** của skill, nhưng không ghi định danh của repository. Tới lần `gh skill update`, `gh` tra lại cặp *owner/tên repo* rồi tải bất cứ thứ gì tên đó đang trỏ tới.

Kịch bản khai thác:

1. Publisher đổi tên account hoặc organization.
2. Người khác giành lại tên cũ (GitHub cho phép, trừ khi tên đã được "retire") và tạo repo cùng tên.
3. `gh skill update` hoặc `gh skill update --all` ghi đè `SKILL.md` cùng file phụ trợ của skill đã cài — và báo cáo như một lần cập nhật bình thường.

Điểm nguy hiểm: **không có gì chạy trong lúc update**, nhưng coding agent nạp skill đó ở phiên sau sẽ làm theo instruction của kẻ chiếm tên. Đây là supply chain tấn công nhắm vào agent, không phải nhắm vào máy bạn ngay lập tức.

Bản vá thay đổi theo hướng ghi thêm **GitHub ID** của repository khi install, và `gh skill update` kiểm tra repo ở tên đã lưu còn đúng là repo đó không; nếu khác hoặc không xác nhận được thì **từ chối cập nhật** và giữ nguyên skill đang có.

Hai điều cần biết khi nâng cấp:

* **Skill cài từ bản cũ không có GitHub ID** — `gh skill update` sẽ cảnh báo trước khi cập nhật. Nên cài lại để `gh` ghi nhận nguồn.
* **`--pin` được bỏ qua khỏi diện ảnh hưởng.** Còn dạng `skill@VERSION` mà không kèm `--pin` thì **không** được coi là pin — vẫn bị update như thường.

{% hint style="warning" %}
Sau khi nâng cấp, hãy rà lại nội dung các skill đã được `gh skill update` cập nhật — đặc biệt skill đến từ publisher từng đổi tên account. Với skill quan trọng, dùng `gh skill install --pin`.
{% endhint %}

## Nhóm 3: `gh codespace jupyter` đưa nội dung từ xa vào origin loopback (`GHSA-mrhx-xw2w-4289`)

`gh codespace jupyter` khởi động JupyterLab trong Codespace rồi mở trong browser. Codespace báo port và URL về cho `gh` — và **cả hai giá trị đều do kẻ tấn công kiểm soát** nếu Codespace đó là của họ (ví dụ tạo từ repo hoặc devcontainer không tin cậy).

Phiên bản bị ảnh hưởng forward port đó về một listener loopback local rồi mở `127.0.0.1` trong browser. Browser coi đó là origin loopback thật — vì nó đúng là vậy; port forwarding trong suốt, không có gì phân biệt nội dung từ xa với service chạy trên máy bạn.

Hai đặc tính của web platform khiến ranh giới này vỡ:

* **Cookie scope theo host, không theo port.** Mọi cookie set cho `127.0.0.1` hoặc `localhost` bởi bất kỳ ứng dụng local nào đều được gửi cho nội dung từ xa — kể cả cookie `HttpOnly` và `Secure`.
* **Dev server local thường tin caller loopback.** Nội dung từ xa đọc được response của các server này mà không vướng cross-origin restriction.

Bản vá trước đó (`GHSA-8cg3-r6g9-fpg2`, `v2.96.0`) chỉ kiểm tra URL báo về dùng HTTP/HTTPS loopback — tức siết scheme và host, nhưng **không thay đổi việc nội dung từ xa được cấp origin local**. Lần này `gh` mở JupyterLab trên chính origin port-forwarding của Codespace, và xác nhận port đã forward là **private** trước khi mở, để token xác thực JupyterLab không lộ trên địa chỉ public.

Bài học tổng quát hơn bài học về `gh`: **port forwarding biến nội dung từ xa thành same-origin với máy bạn.** Bất cứ công cụ nào forward một port từ môi trường không tin cậy về `localhost` đều đang mở cùng một cánh cửa, trừ khi nó dùng origin riêng của môi trường từ xa.

## Thay đổi hành vi: `gh auth logout` giờ thu hồi token

Đây là thay đổi dễ gây bất ngờ nhất, không phải lỗ hổng mà là sửa một điểm yếu thiết kế: trước 2.106.0, logout chỉ xoá credential local, còn OAuth token vẫn **hiệu lực** trên phía GitHub.

Hành vi mới:

* **Mặc định thu hồi** OAuth token của account được chọn trước khi xoá credential local. Bản copy của cùng token dùng ở nơi khác cũng ngừng hoạt động.
* **`--no-revoke`** giữ hành vi cũ: xoá local, không gọi mạng, kèm cảnh báo token chưa bị thu hồi.
* **Token cấp độc lập không bị thu hồi** — chỉ token của GitHub CLI. Các loại token khác và định dạng không nhận diện được thì xoá local kèm cảnh báo.
* **Xoá luôn credential HTTPS** của host khỏi Git credential helper. Nếu bước dọn dẹp này lỗi, lệnh vẫn thành công nhưng in cảnh báo.
* **Thu hồi thất bại thì giữ credential local** để bạn thử lại, và lệnh trả về lỗi. Nếu không tìm thấy refreshable token, `gh` refresh một lần, lưu credential mới rồi thử thu hồi lại.

{% code title="Logout đúng cách" overflow="wrap" %}
```bash
# Thu hồi token + xoá credential local (mặc định từ 2.106.0)
gh auth logout

# Chỉ xoá local, không gọi mạng — token vẫn còn hiệu lực
gh auth logout --no-revoke

# Chỉ định host và account, hữu ích trên máy dùng nhiều tài khoản
gh auth logout --hostname enterprise.internal --user monalisa
```
{% endcode %}

{% hint style="danger" %}
Nếu máy CI hoặc máy dùng chung đang chạy `gh auth logout` với giả định "chỉ dọn local", hãy kiểm tra lại. Từ 2.106.0 lệnh này cần mạng; trong môi trường bị chặn ra ngoài, nó sẽ **thất bại và giữ credential local** thay vì im lặng xoá.
{% endhint %}

## Sửa lỗi nhỏ khác trong cùng bản

* **`gh run view`** giữ được log output sau các dòng dài hơn 64 KiB — trước đó phần sau dòng dài bị mất (PR #15065).
* **`gh auth refresh`** giữ lại credential hợp lệ đã được tiến trình khác refresh, thay vì ghi đè khi bị từ chối (PR #15159).
* **GitHub Enterprise Server trước 3.23:** yêu cầu expiring credential giờ **lùi về token không hết hạn kèm cảnh báo** thay vì lỗi `invalid_scope`. Áp dụng cho `gh auth login`, `gh auth refresh` và setting `expiring_credentials` (PR #15109).
* **Tài liệu Event Streams** ghi rõ sự kiện có thể được giao **nhiều hơn một lần**, nên consumer phải idempotent (PR #15094).

## Checklist sau khi nâng cấp

- [ ] `gh --version` trả về `2.106.0` trở lên.
- [ ] Rà script/CI có dùng `gh api`, `gh release download -`, `gh pr diff` với nội dung từ nguồn không tin cậy — xác nhận không phụ thuộc vào việc in escape sequence.
- [ ] Kiểm tra chỗ nào đang dùng `--allow-escape-sequences`; thu hẹp lại nếu không thật sự cần.
- [ ] Cài lại các skill đã install bằng bản cũ để `gh` ghi GitHub ID; rà nội dung skill vừa được update.
- [ ] Pin các skill quan trọng bằng `gh skill install --pin`.
- [ ] Rà quy trình `gh auth logout` (nhất là CI) — chấp nhận gọi mạng, hoặc chuyển sang `--no-revoke` nếu thật sự chỉ muốn dọn local.
- [ ] Trên GHES < 3.23, xác nhận hành vi fallback token không hết hạn là chấp nhận được.

## Kết luận

v2.106.0 là bản vá "âm thầm" điển hình: không CVE, severity Low, không có bài changelog riêng trên github.blog, nhưng chạm vào đúng những đường mà `gh` hay được dùng nhất — đọc nội dung từ xa và forward port từ Codespace.

Hai bài học mang sang công cụ khác:

1. **Chặn escape sequence phải chặn cả dạng UTF-8 của C1**, không chỉ `ESC`. Bất kỳ CLI nào in nội dung do người khác kiểm soát đều cần kiểm tra này.
2. **Xác định danh tính nguồn bằng ID, không bằng tên.** Owner/tên repo có thể đổi và bị chiếm lại; đây là mẫu lỗi lặp lại ở mọi hệ thống package registry.

## Nguồn tham khảo

* [GitHub CLI v2.106.0 — release notes](https://github.com/cli/cli/releases/tag/v2.106.0) — đăng 25/11/2026
* [GHSA-45h6-2fh4-pr93 — Escape sequence check misses C1 control characters](https://github.com/cli/cli/security/advisories/GHSA-45h6-2fh4-pr93)
* [GHSA-4946-22jg-pg7m — Verbose/debug logging bypasses escape sequence check](https://github.com/cli/cli/security/advisories/GHSA-4946-22jg-pg7m)
* [GHSA-5v78-vjjq-j2fj — Terminal escape sequence injection in `gh codespace ports`](https://github.com/cli/cli/security/advisories/GHSA-5v78-vjjq-j2fj)
* [GHSA-3j6c-526c-w465 — Terminal escape sequence injection in `gh agent-task view --log`](https://github.com/cli/cli/security/advisories/GHSA-3j6c-526c-w465)
* [GHSA-q2rq-2r2v-2jm5 — `gh skill update` installs from a different repository reusing the name](https://github.com/cli/cli/security/advisories/GHSA-q2rq-2r2v-2jm5)
* [GHSA-mjfw-qpmw-c8p9 — Terminal escape sequence injection in `gh skill install`/`search`](https://github.com/cli/cli/security/advisories/GHSA-mjfw-qpmw-c8p9)
* [GHSA-mrhx-xw2w-4289 — `gh codespace jupyter` exposes localhost cookies](https://github.com/cli/cli/security/advisories/GHSA-mrhx-xw2w-4289)
* [gh auth logout — manual](https://cli.github.com/manual/gh_auth_logout)
* [GitHub CLI — repository](https://github.com/cli/cli)

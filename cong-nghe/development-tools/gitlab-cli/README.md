---
description: >-
  GitLab CLI (glab): cài đặt, xác thực, 4 cấp cấu hình, bộ lệnh cốt lõi cùng
  điểm tin v1.134.0 và v1.135.0.
---

# GitLab CLI (glab) — đưa GitLab vào terminal

`glab` là **CLI chính thức của GitLab**, viết bằng Go, phát hành theo giấy phép MIT, mã nguồn tại repo `gitlab-org/cli`. Công cụ này đưa issue, merge request, pipeline, release về đúng chỗ bạn đang làm việc là terminal — không phải chuyển tab, không phải mở browser.

Bài viết gồm 3 phần: hiểu `glab` khác `git` ở đâu, dựng cấu hình chuẩn cho máy dev, và điểm qua hướng mở rộng mới nhất của `glab` (từ công cụ review code sang nền tảng cho agent, package registry và AI governance).

* **Docs:** [docs.gitlab.com/cli](https://docs.gitlab.com/cli/)
* **Repo:** [gitlab.com/gitlab-org/cli](https://gitlab.com/gitlab-org/cli)
* **Releases:** [gitlab.com/gitlab-org/cli/-/releases](https://gitlab.com/gitlab-org/cli/-/releases)

---

## glab là gì và khác `git` ở đâu

Hai công cụ giải quyết hai tầng vấn đề khác nhau, và chúng bổ trợ chứ không thay thế nhau:

| Tiêu chí | `git` | `glab` |
|---|---|---|
| Phạm vi | Thao tác trên repository cục bộ và remote Git | Thao tác trên **nền tảng GitLab** qua API |
| Đối tượng chính | commit, branch, tag, remote | merge request, issue, pipeline, job, release, variable |
| Xác thực | SSH key / credential helper | OAuth, personal access token, CI job token |
| Đơn vị cấu hình | `.git/config`, `~/.gitconfig` | `config.yml` theo 4 cấp + biến môi trường |
| Khi nào dùng | Viết code, tạo commit, push/pull | Review MR, chạy lại job, tạo release, query API |

Nói ngắn: `git` lo phần **lịch sử mã nguồn**, `glab` lo phần **quy trình trên GitLab**. Một workflow điển hình là `git push` xong thì `glab mr create --fill` để mở MR ngay trong terminal.

**Phạm vi hỗ trợ:**

* **Nền tảng:** GitLab.com, GitLab Self-Managed và GitLab Dedicated.
* **Tier:** Free, Premium, Ultimate.
* **Nhiều instance:** `glab` hỗ trợ nhiều instance đã xác thực cùng lúc, và tự nhận hostname đã đăng nhập từ các `git remote` trong thư mục làm việc.
* **Phiên bản GitLab:** hỗ trợ chính thức từ GitLab 16.0 trở lên; một số lệnh có thể yêu cầu bản mới hơn.

{% hint style="info" %}
Các lệnh trả về danh sách đều phân trang. Dùng `--page` và `--per-page` để điều hướng, và mức trần phân trang vẫn theo cấu hình của instance GitLab bạn kết nối.
{% endhint %}

---

## Cài đặt và xác thực

### Cài đặt

{% tabs %}
{% tab title="Homebrew" %}
Homebrew là package manager được hỗ trợ chính thức cho macOS, Linux và Windows (qua WSL).

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
brew install glab
brew upgrade glab   # cập nhật
```
{% endcode %}
{% endtab %}
{% tab title="Binary / build từ source" %}
Cách nhanh nhất là tải binary phù hợp hệ điều hành tại [trang Releases](https://gitlab.com/gitlab-org/cli/-/releases). Các cách cài khác do cộng đồng duy trì, không nằm trong nhóm được hỗ trợ chính thức.

Build từ source cần `make` và Go ở phiên bản trong `go.mod` (bản chính thức build theo `.tool-versions`):

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
git clone https://gitlab.com/gitlab-org/cli.git
cd cli && make build && make install   # cài vào $GOPATH/bin
glab version
```
{% endcode %}
{% endtab %}
{% endtabs %}

### Xác thực

Cách nhanh nhất là chạy setup tương tác. Nếu đang đứng trong một Git repository, `glab` tự phát hiện các instance GitLab từ `git remote` và đưa ra làm lựa chọn:

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
glab auth login
glab auth status

# GitLab.com: đọc token từ file, không lọt vào shell history
glab auth login --stdin < myaccesstoken.txt

# Self-Managed / Dedicated: chỉ rõ hostname
glab auth login --hostname gitlab.example.com --stdin < myaccesstoken.txt
```
{% endcode %}

Ba phương thức xác thực chính:

* **OAuth:** với GitLab.com chọn **Web** (qua browser) hoặc **Device** (môi trường headless như SSH session, container — hiện mã một lần và URL xác minh để mở trên thiết bị khác).
* **Personal access token:** cần scope `api` và `write_repository`; nạp qua stdin để token không lọt vào shell history.
* **CI job token:** dùng `CI_JOB_TOKEN` tự động trong pipeline (xem mục chuyển từ `release-cli` bên dưới).

Thứ tự ưu tiên token khi chạy lệnh: `GITLAB_TOKEN` → `GITLAB_ACCESS_TOKEN` → `OAUTH_TOKEN` (chỉ áp cho host tin cậy) → credential đã lưu cho host (keyring hoặc file config) → `CI_JOB_TOKEN` nếu bật auto-login. Không tìm thấy token thì request được gửi ở dạng chưa xác thực.

{% hint style="warning" %}
Đừng đặt `GITLAB_TOKEN=$CI_JOB_TOKEN`. `glab` gửi `GITLAB_TOKEN` trong header `PRIVATE-TOKEN` — header này không nhận CI job token, request sẽ lỗi `401 Unauthorized` (hoặc `404 Not Found` ở endpoint có hỗ trợ job token). Muốn dùng job token thì bật `GLAB_ENABLE_CI_AUTOLOGIN`.
{% endhint %}

Mặc định credential lưu trong keyring của hệ điều hành (Keychain trên macOS, Credential Manager trên Windows, Secret Service trên Linux). Nếu không có keyring, hoặc khi truyền `--insecure-storage`, hoặc khi `GITLAB_CI`/`CI` là `true`, `glab` lưu plaintext vào file config và in cảnh báo.

---

## Cấu hình: 4 cấp và thứ tự tìm file

`glab` theo **XDG Base Directory Spec**, cho phép cấu hình ở 4 cấp:

| Cấp | Đường dẫn | Cách ghi | Ghi chú |
|---|---|---|---|
| System-wide | `/etc/xdg/glab-cli/config.yml` (hoặc `$XDG_CONFIG_DIRS/glab-cli/config.yml`) | Do distro/admin đặt sẵn | Dùng cho Linux distribution và quản trị hệ thống; cấu hình của user ghi đè |
| Global (per-user) | `~/.config/glab-cli/config.yml` (hoặc `$XDG_CONFIG_HOME/...`) | `glab config set --global editor vim` | Đổi thư mục bằng `GLAB_CONFIG_DIR` |
| Repo-local | `.git/glab-cli/config.yml` | `glab config set git_protocol ssh` (đứng trong repo) | Chỉ áp cho repository hiện tại |
| Per-host | Luôn lưu trong file global | `glab config set git_protocol ssh --host gitlab.example.org` | Có hay không có cờ `--global` đều ghi vào file global |

### Thứ tự tìm file và vị trí theo hệ điều hành

**File đầu tiên tìm thấy sẽ được dùng**, theo thứ tự: `$GLAB_CONFIG_DIR/config.yml` (khi biến này được set) → `~/.config/glab-cli/config.yml` (vị trí legacy, giữ để tương thích ngược) → `$XDG_CONFIG_HOME/glab-cli/config.yml` → `$XDG_CONFIG_DIRS/glab-cli/config.yml` (mặc định `/etc/xdg/glab-cli/config.yml`).

Đừng hard-code đường dẫn — chạy `glab config path` để biết chính xác `glab` đang đọc file nào, và `glab config path --dir` để lấy thư mục cha. Lệnh này in đường dẫn kể cả khi file chưa tồn tại.

Khi **không có** file legacy, `glab` dùng vị trí theo platform: Linux `~/.config/glab-cli/config.yml`, macOS `~/Library/Application Support/glab-cli/config.yml`, Windows `%LOCALAPPDATA%\glab-cli\config.yml`.

{% hint style="warning" %}
Nếu tồn tại cả file legacy (`~/.config/glab-cli/config.yml`) và file theo platform, `glab` dùng file legacy và in cảnh báo. Nên gộp về một vị trí duy nhất để tránh sửa nhầm file không được đọc. File config của user phải có mode `600`; file system-wide bị từ chối nếu group hoặc other có quyền ghi.
{% endhint %}

### Biến môi trường quan trọng

Hầu hết key cấu hình đều có biến môi trường tương ứng, và **biến môi trường thắng file config**. Đây cũng là cách chuẩn hoá setup cho cả tổ chức: đặt biến tập trung, mỗi user chỉ còn bước xác thực.

| Biến | Việc nó làm |
|---|---|
| `GITLAB_HOST` / `GITLAB_URI` / `GL_HOST` | Hostname GitLab mặc định (mặc định `gitlab.com`). Trong repo, remote ở host khác sẽ được ưu tiên; nhưng host đến từ biến môi trường luôn thắng, và `glab` báo lỗi nếu không remote nào khớp |
| `GITLAB_API_HOST` | Host cho endpoint API, mặc định chính là host |
| `GITLAB_TOKEN` | Access token; chỉ được gửi tới host do `GITLAB_HOST`/`GITLAB_REPO` chỉ định và các host đã có trong file config |
| `GITLAB_ORGANIZATION_ID` | ID số của organization; gửi kèm HTTP header để deployment GitLab Cells định tuyến request |
| `GITLAB_SSH_HOST` | Hostname thay thế cho thao tác Git qua SSH (khi SSH khác hostname HTTP/API) |
| `GITLAB_SUBFOLDER` | Subfolder nơi GitLab được cài (khi chạy dưới `https://example.com/gitlab/`) |
| `GITLAB_REPO` | Repository mặc định cho các lệnh nhận `--repo` |
| `GLAB_CONFIG_DIR` | Thư mục chứa file config global; ưu tiên hơn các vị trí XDG |

Một số biến điều khiển hành vi của chính `glab`:

* **`GLAB_CHECK_UPDATE`** (mặc định `true`): cho phép tự kiểm tra bản mới; đặt `true` cũng **ép kiểm tra ngay**, bỏ qua chu kỳ 24 giờ.
* **`GLAB_SHOW_WHATS_NEW`** (mặc định `true`): banner một lần sau khi nâng cấp, trỏ tới `glab whatsnew`; không hiện khi stderr không phải terminal, hoặc khi `CI`/`GITLAB_CI` là `true`.
* **`GLAB_NO_MINDER_PROMPT`** (mặc định `false`): tắt lời nhắc chạy `glab minder setup` trong project có bật AI Governance. Trả lời `Never` cho prompt cũng set biến này thành `true`.
* **`GLAB_DEBUG`**: in thêm log — lệnh Git bên dưới, alias đã mở rộng, chi tiết lỗi DNS. `GLAB_DEBUG_HTTP` in cả request/response HTTP đầy đủ của `glab api`.
* **`GLAB_*_CLI_BINARY_PATH`**: trỏ tới binary cục bộ thay cho bản được `glab` quản lý (`GLAB_DUO_CLI_BINARY_PATH`, `GLAB_MINDER_CLI_BINARY_PATH`, `GLAB_ORBIT_CLI_BINARY_PATH`) — bỏ qua bước tải, kiểm tra phiên bản và cập nhật.
* **`GLAB_MINDER_CLI_AUTO_DOWNLOAD`** / **`GLAB_MINDER_CLI_AUTO_RUN`**: bỏ prompt tải/chạy binary — cần thiết trong môi trường không tương tác như CI.

{% hint style="warning" %}
Biến môi trường **không scope theo host**. Một biến như `GITLAB_API_HOST` áp cho mọi host. Nếu bạn làm việc với nhiều instance GitLab, hãy dùng file config thay vì biến môi trường. Một số key có cả dạng `GLAB_` và dạng không tiền tố (dạng không tiền tố giữ để tương thích ngược) — setup mới nên dùng dạng `GLAB_`.
{% endhint %}

---

## Bộ lệnh cốt lõi

Cú pháp chung: `glab <command> <subcommand> [flags]`.

| Nhóm lệnh | Dùng để làm gì | Ví dụ |
|---|---|---|
| `glab mr` | Tạo, xem, duyệt, approve merge request | `glab mr list --assignee=@me`, `glab mr approve 235` |
| `glab issue` | Tạo và quản lý issue, gắn milestone/label | `glab issue create -m release-2.0.0 -t "My title here" --label important` |
| `glab ci` / `glab job` | Xem, retry pipeline; thao tác trên từng job | `glab ci status --live`, `glab ci config compile --job <tên>` |
| `glab release` / `glab changelog` | Release và changelog | `glab release create <tag> --name ... --notes ...` |
| `glab repo` / `glab search` | Repository, project; tìm code trong project | `glab repo clone <group>/<project>` |
| `glab variable` / `glab deploy-token` / `glab securefile` | CI/CD variable, deploy token, secure file | `glab variable list` |
| `glab runner` / `glab runner-controller` / `glab schedule` | Runner và lịch chạy pipeline | `glab schedule list` |
| `glab label` / `glab milestone` / `glab iteration` | Phân loại và lập kế hoạch công việc | `glab label list` |
| `glab todo` / `glab timelog` / `glab incident` | Việc cần làm, log thời gian, sự cố | `glab todo list` |
| `glab token` / `glab ssh-key` / `glab gpg-key` / `glab deploy-key` | Quản lý credential và khoá | `glab ssh-key list` |
| `glab cluster` / `glab opentofu` | GitLab Agent cho Kubernetes; tích hợp Terraform/OpenTofu | `glab cluster agent list` |
| `glab packages` / `glab container-registry` | Package và container registry | `glab packages list` |
| `glab config` / `glab auth` / `glab alias` / `glab completion` | Cấu hình, xác thực, alias, completion | `glab config path`, `glab auth status` |
| `glab check-update` / `glab whatsnew` | Kiểm tra bản mới; xem release notes | `glab whatsnew --since v1.80.0` |

Xem danh sách đầy đủ bằng `glab --help` hoặc tại [trang Commands](https://docs.gitlab.com/cli/commands/).

### `glab api` — cửa hậu ra toàn bộ GitLab API

Khi một thao tác chưa có lệnh riêng, `glab api` gọi thẳng REST API v4 hoặc GraphQL với credential đã có. Endpoint nhận các placeholder lấy từ repo hiện tại: `:branch`, `:fullpath`, `:group`, `:id`, `:namespace`, `:repo`, `:user`, `:username`.

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
glab api projects/:fullpath/releases                      # REST
glab api issues --paginate --output ndjson | jq '.'       # mọi trang, NDJSON
glab api graphql -f query='query { currentUser { username } }'
```
{% endcode %}

Hai điều dễ vấp: thêm bất kỳ `--field` nào là method tự đổi thành `POST` (muốn `GET` kèm query param thì ghi rõ `--method GET`); và `glab api` **không retry** — gặp `429` sẽ thoát kèm thời gian chờ đọc từ `Retry-After`/`RateLimit-Reset`.

Về cập nhật phiên bản: `glab check-update` (alias `glab update`) chạy tay thì **luôn** kiểm tra, còn khi tự chạy sau lệnh khác thì tối đa **1 lần/24 giờ** — tắt bằng `glab config set check_update false`. `glab whatsnew [version]` xem release notes (mặc định mọi bản từ lần chạy trước, tối đa **10 bản gần nhất**), với `--latest` hoặc `--since v1.80.0`.

---

## Nhóm lệnh mới: glab đang mở rộng ra ngoài review code

Điểm đáng chú ý nhất của `glab` trong giai đoạn gần đây là nó không dừng ở MR/issue nữa, mà trở thành **lớp vỏ quản lý binary và credential** cho các sản phẩm khác của GitLab. `glab` tải, kiểm tra và cập nhật binary phụ giúp bạn ở lần dùng đầu tiên.

### `glab duo cli` — GitLab Duo CLI trong terminal

Chạy GitLab Duo CLI (Duo Agent Platform) ngay trong terminal, với 2 chế độ:

* **Interactive (mặc định):** `glab duo cli` mở một session cho nhiều prompt, có build mode và plan mode.
* **Headless:** `glab duo cli run --goal "<prompt>"` chạy một prompt rồi thoát — dùng cho runner, script, workflow tự động.

Điểm hay: `glab` lo phần xác thực, bạn chỉ đăng nhập một lần. Yêu cầu GitLab **19.2 trở lên**, đã chạy `glab auth login`, và có default GitLab Duo namespace (hoặc đứng trong project có quyền dùng Duo).

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
glab duo cli                                     # session tương tác
glab duo cli run --goal "Fix the failing tests"  # headless, cho script/CI
glab duo cli --model claude_sonnet_4_6           # cờ truyền xuống Duo CLI
glab duo cli --yes                               # không prompt
```
{% endcode %}

### `glab minder` — AI governance và Endpoint Agent Platform (EXPERIMENTAL)

Quản trị AI governance cho agent bên ngoài, đồng thời chạy GitLab Endpoint Agent Platform (`agent-client`) qua `glab`. Ba subcommand lo phần governance: `setup`, `doctor`, `audit`. Mọi lệnh và cờ khác được chuyển nguyên văn xuống `agent-client`, trừ các cờ do `glab` quản (`--install`, `--update`, `--yes`) và lệnh `update`.

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
glab minder install                 # cài Endpoint Agent Platform vào coding agent
glab minder hook claude-code
glab minder doctor                  # chẩn đoán cấu hình
glab minder --install               # chỉ cài binary, không chạy
glab minder update
```
{% endcode %}

Phần chạy `agent-client` hiện **chỉ hỗ trợ Linux**.

### `glab dependency-firewall` — chặn package theo policy (BETA)

Lệnh này chạy package manager **qua một proxy cục bộ**: mỗi lần package manager tải hay publish một package, `glab` đọc tên + phiên bản, hỏi GitLab đánh giá package đó theo policy của project trong Git remote, rồi chặn package bị block bằng **HTTP 403** kèm lý do. Package được phép hoặc bị cảnh báo thì đi qua bình thường.

* **Log:** mọi package bị chặn/cảnh báo được ghi vào `.gitlab/df/ci-log.json`; nên thêm `.gitlab/df/` vào `.gitignore`.
* **Kết quả:** package bị chặn in `✖`, bị cảnh báo in `▲`; có ít nhất một package bị chặn thì summary ra stderr, chỉ có cảnh báo thì ra stdout.
* **Cache:** kết quả đánh giá được cache trong một lần chạy — package xuất hiện nhiều lần trong cây dependency chỉ bị đánh giá một lần.
* **Fallback:** khi GitLab không phản hồi và fallback `allow`/`warn` của project chưa hết hạn, `glab` dùng fallback đó; file lưu ở `.gitlab/df/policy-summary.json`.
* **`ci-summary`:** trả exit code **3** khi có package bị chặn — tiện để fail job.

{% hint style="warning" %}
Đây **không phải egress filter**. Proxy chỉ kiểm tra những request nó nhận diện là tải/upload package; mọi request khác được forward nguyên vẹn tới host mà package manager yêu cầu. Nó cũng không giới hạn host mà package manager có thể tới.
{% endhint %}

{% code title=".gitlab-ci.yml — dùng Dependency Firewall trong job" overflow="wrap" lineNumbers="true" %}
```yaml
install:
  variables:
    GLAB_ENABLE_CI_AUTOLOGIN: "true"
  script:
    - glab dependency-firewall npm ci
```
{% endcode %}

Trong CI, cần `git` trong image (trừ khi set `GITLAB_REPO` = `$CI_PROJECT_PATH`), và nếu muốn fallback hoạt động khi GitLab gặp sự cố thì phải **cache** file `.gitlab/df/policy-summary.json` giữa các job bằng `cache:paths`. Job dùng `GIT_STRATEGY: none` sẽ không có fallback.

### `glab artifact-registry` — đổi credential lấy token ngắn hạn (EXPERIMENTAL)

Đổi credential GitLab lấy **token ngắn hạn** cho Artifact Registry. Ba subcommand: `get-token`, `login`, `status`. `login` có cờ theo từng package manager: `--docker`, `--dnf`, `--maven`, `--gradle`, `--npm`, `--yarn`, `--sbt`, `--apt`, `--go`.

{% code title="terminal" overflow="wrap" lineNumbers="true" %}
```bash
# Docker: đăng ký glab làm credential helper
glab artifact-registry login --docker --registry registry.example.com

# Maven: token 2 giờ
glab artifact-registry login --maven --registry https://ar.example.com --duration 2h

# dnf: cần root vì ghi vào /etc/yum.repos.d
sudo glab artifact-registry login --dnf \
  --registry https://ar.example.com/my-handle/rpm/my-repository
```
{% endcode %}

Vài đặc điểm cần nhớ theo từng manager:

* **`--apt`:** ghi `/etc/apt/auth.conf.d/{repository}.conf` mode `0600` và tải khoá về `/etc/apt/keyrings/{repository}.asc`, đối chiếu fingerprint trước khi ghi → **phải chạy bằng root**. `sudo` reset `HOME` và làm mất `GITLAB_TOKEN`, nên cần `sudo glab auth login` trước, hoặc `sudo --preserve-env=GITLAB_TOKEN,GITLAB_HOST`. Lệnh in ra một systemd service + timer chạy lại mỗi **1/3 `--duration`**; trên máy không có systemd thì dùng cron.
* **`--dnf`:** ghi `/etc/yum.repos.d/{repository}.repo`, token ở `/etc/dnf/vars/artoken_{host}_{handle}` (chỉ root đọc), khoá ở `/etc/pki/rpm-gpg/RPM-GPG-KEY-glab-{repository}`. Token luôn là **12 giờ**, và `glab` cài `glab-dnf-{repository}.timer` để refresh mỗi **4 giờ** (bỏ qua bằng `--no-refresh-timer`).
* **`--go`:** ghi entry vào `~/.netrc` (hoặc `NETRC`). Registry phải là **https** vì `go` chỉ gửi credential qua HTTPS. Bạn vẫn phải tự set `GOPROXY`, `GONOPROXY=none` và `GONOSUMDB`.
* **`--maven` / `--gradle`:** ghi vào `~/.m2/settings.xml` / `~/.gradle/gradle.properties`, khoá theo `--registry-alias`. Token lưu dạng plaintext nên đừng đưa file cấu hình vào version control.

Thời hạn token: mặc định `--duration 15m`, tối đa **12 giờ**; `--docker` và `--dnf` bỏ qua `--duration`.

### `glab orbit` — GitLab Orbit CLI (EXPERIMENTAL)

Chạy GitLab Orbit CLI qua `glab`. `glab` tải binary và **truyền credential đã resolve mỗi lần gọi**, nên các lệnh remote như `glab orbit query` không cần login riêng. Hai lệnh hay dùng: `glab orbit --yes skills get orbit` (cài binary không prompt rồi nạp skill Orbit cho coding agent) và `glab orbit update` (cập nhật binary).

Điều kiện: đã `glab auth login`, và Orbit phải được bật cho namespace của bạn (feature flag `knowledge_graph`).

---

## Điểm tin: có gì mới trong v1.134.0 và v1.135.0

Hai bản phát hành sát nhau cho thấy rõ trọng tâm đang dồn vào **Artifact Registry**, **Dependency Firewall** và **minder**.

### v1.134.0 — phát hành 2026-12-01 12:18 UTC

Changelog 45 mục: 15 features, 10 bug fixes, 6 docs, 5 maintenance, 7 dependencies, 2 others. Trong đó **6 mục thuộc `artifact-registry`** và **5 mục thuộc `minder`**.

* **Artifact Registry:** thêm `--apt` cho `login`; thêm `login --dnf` cho repo RPM (phần 2/3); tải và kiểm tra khoá ký RPM (phần 1/3); đổi CI/CD ID token với fallback `CI_JOB_TOKEN` (phần 2/8); in systemd timer cho `login --apt`; báo build attribution trên token đã đổi (phần 1/8).
* **Dependency Firewall:** áp fallback `allow`/`warn` của project khi GitLab không phản hồi (5xx trừ 501, 429, lỗi dial/connection refused/DNS tạm), lưu ở `.gitlab/df/policy-summary.json` kèm `expires_at`. Các trường hợp **vẫn chặn**: timeout, 4xx, lỗi TLS, refresh token lỗi, file bị Git track.
* **`feat(list)`:** cờ ngày nhận **ngày tương đối** kiểu `-7d`, `2w` (đơn vị `d`, `w`, `m`, `y`), áp cho `issue list`, `incident list`, `mr list`, `ci list`. Ngày tương đối tính theo timezone của máy (đầu ngày), nên trong CI/script nên dùng RFC 3339 hoặc `TZ=UTC`.
* **`feat(repo)`:** `glab repo list --paginate` lấy tiếp các trang (mặc định vẫn 1 trang, vẫn giữ `--all` cho filter ownership); `glab repo clone HOST/GROUP/PROJECT` nhận host đã khai báo trong `hosts:`.
* **`glab ci config compile --job <tên>`:** in shell script đã resolve của job đó — gồm `before_script` + `script` + `after_script`.
* **`glab minder`:** so khớp tool call với policy snapshot, tái dùng session GitLab theo project, tách session theo project, báo lỗi khi thiếu hook, chặn `setup`/`uninstall` phát ra từ coding agent.
* **Bug fix đáng chú ý:** `fix(ci)` giảm số API call của `ci status --live`; `fix(cmdutils)` parse URL MR/issue có path segment 1 ký tự; `fix(mr)` giải thích lỗi thiếu local ref khi dùng `--fill`; `fix(repo)` loại repo archived khỏi candidate push target; `fix(df)` thêm alias `mvn`.

### v1.135.0 — phát hành 2026-12-03 04:30 UTC

Changelog 16 mục: 7 features, 4 bug fixes, 2 maintenance, 2 dependencies, 1 other.

* **Artifact Registry:** thêm `--go` cho `login`; cài khoá apt đã kiểm tra trong `login --apt`; tự refresh token dnf bằng systemd timer (phần 3/3); dùng token do template CI/CD export (phần 3/8).
* **Dependency Firewall:** nhận diện thêm `npx`, `pnpx`, `yarnpkg`, `uvx`; và `pip3`, `python -m pip`, `bundler`.
* **`glab minder`:** nhắc chạy `glab minder setup` sau lệnh trong project có AI Governance; sửa việc đồng bộ lại session đã hoàn tất khi agent tiếp tục chạy.
* **`fix(variable)`:** quote giá trị và kiểm tra key trong `export env` / `export output`.

Xem chi tiết đầy đủ bằng `glab whatsnew` ngay trên máy bạn — nội dung release notes lấy trực tiếp từ kênh phát hành chính thức.

---

## Chuyển từ `release-cli` sang `glab` trong CI

`release-cli` đã **deprecated từ GitLab 18.0** và dự kiến bị loại bỏ ở **20.0**; công cụ thay thế là GitLab CLI. Đây là breaking change, nên các job release cần được cập nhật.

### Trường hợp 1: job dùng keyword `release`

Đổi image sang `registry.gitlab.com/gitlab-org/cli:latest`:

{% code title=".gitlab-ci.yml — keyword release" overflow="wrap" lineNumbers="true" %}
```yaml
release_job:
  stage: release
  image: registry.gitlab.com/gitlab-org/cli:latest
  rules:
    - if: $CI_COMMIT_TAG
  script:
    - echo "Running the release job."
  release:
    tag_name: $CI_COMMIT_TAG
    name: 'Release $CI_COMMIT_TAG'
    description: 'Release created using the CLI.'
```
{% endcode %}

### Trường hợp 2: job gọi `release-cli` trong `script`

Đổi sang `glab release create`. Phần xác thực chọn một trong hai cách:

* **CI job token:** đặt `GLAB_ENABLE_CI_AUTOLOGIN: "true"` — `glab` gửi `CI_JOB_TOKEN` trong header `JOB-TOKEN`, header mà Releases API chấp nhận.
* **Access token:** đặt `GITLAB_TOKEN` bằng personal/project/group access token có scope `api`.

{% code title=".gitlab-ci.yml — glab release create" overflow="wrap" lineNumbers="true" %}
```yaml
release_job:
  stage: release
  image: registry.gitlab.com/gitlab-org/cli:latest
  rules:
    - if: $CI_COMMIT_TAG
  variables:
    GLAB_ENABLE_CI_AUTOLOGIN: "true"   # hoặc: GITLAB_TOKEN: $RELEASE_ACCESS_TOKEN
  script:
    - |
      glab release create "$CI_COMMIT_TAG" \
      --name "Release $CI_COMMIT_TAG" \
      --notes "Release created with glab."
```
{% endcode %}

{% hint style="danger" %}
Không đặt `GITLAB_TOKEN: $CI_JOB_TOKEN`. `glab` gửi `GITLAB_TOKEN` trong header `PRIVATE-TOKEN`, trong khi Releases API chỉ nhận job token ở header `JOB-TOKEN` — kết hợp này trả về `404 Not Found`. Muốn dùng job token thì dùng `GLAB_ENABLE_CI_AUTOLOGIN: "true"`.
{% endhint %}

Hiện các job dùng keyword `release` vẫn có logic fallback sang `release-cli` nếu runner không có phiên bản `glab` yêu cầu. Fallback này dự kiến bị bỏ cùng lúc với `release-cli` ở GitLab 20.0, nên đừng dựa vào nó.

---

## Lưu ý: trạng thái tính năng và bản vá bảo mật

### Trạng thái các nhóm lệnh mới

Đừng triển khai production dựa trên giả định các lệnh này đã ổn định:

* **`glab duo cli`:** dùng được, yêu cầu GitLab 19.2+.
* **`glab minder`:** **EXPERIMENTAL** — có thể thay đổi hoặc bị xoá bất kỳ lúc nào; phần chạy `agent-client` chỉ trên Linux.
* **`glab dependency-firewall`:** **BETA** — có thể không ổn định, breaking change có thể xảy ra ngoài bản major.
* **`glab artifact-registry`:** **EXPERIMENTAL**.
* **`glab orbit`:** **EXPERIMENTAL**, cần feature flag `knowledge_graph`.

Ngoài ra, chính sách của dự án cho phép breaking change ở bản minor/patch trong một số trường hợp: vá bảo mật, sửa bug cần thay đổi hành vi, hoặc làm rõ đặc tả gây nhầm lẫn. Tính năng experimental thì không được bảo đảm ổn định.

### Bản vá bảo mật ở v1.133.0

Bản **v1.133.0 (2026-11-25)** có bản vá `fix(config): stop repository-local config choosing programs glab runs`.

* **Trước bản vá:** config đặt trong repository có thể chọn `editor`, `browser`, `glab_pager` — tức là một repo độc hại có thể khiến `glab` chạy chương trình do nó chỉ định.
* **Từ bản vá:** cấu hình trong repo không còn chọn được ba key này nữa; `glab config set` cho chúng sẽ ghi vào **file global**.

Bản vá được merge qua MR [!4552](https://gitlab.com/gitlab-org/cli/-/merge_requests/4552) ngày 25/11/2026, lấy từ nhánh riêng `gitlab-org/security/cli` (MR !29) và đã qua PSIRT review. Không có CVE công bố tại thời điểm viết bài. Nếu team bạn có nhiều máy chạy `glab` trên repo bên ngoài, nên xác nhận phiên bản tối thiểu bằng `glab version`.

---

## Tài liệu tham khảo

* [GitLab CLI (glab) — tổng quan](https://docs.gitlab.com/cli/)
* [Configure the CLI — 4 cấp cấu hình và biến môi trường](https://docs.gitlab.com/cli/configuration/)
* [Authenticate with GitLab](https://docs.gitlab.com/cli/authentication/)
* [Danh sách lệnh glab](https://docs.gitlab.com/cli/commands/)
* [glab api](https://docs.gitlab.com/cli/api/)
* [glab duo cli](https://docs.gitlab.com/cli/duo/cli/)
* [glab minder](https://docs.gitlab.com/cli/minder/)
* [glab dependency-firewall](https://docs.gitlab.com/cli/dependency-firewall/)
* [glab artifact-registry login](https://docs.gitlab.com/cli/artifact-registry/login/)
* [glab orbit](https://docs.gitlab.com/cli/orbit/)
* [glab check-update](https://docs.gitlab.com/cli/check-update/)
* [glab whatsnew](https://docs.gitlab.com/cli/whatsnew/)
* [Release CLI tool (deprecated) — hướng dẫn migrate](https://docs.gitlab.com/user/project/releases/release_cli/)
* [Release v1.134.0](https://gitlab.com/gitlab-org/cli/-/releases/v1.134.0)
* [Release v1.135.0](https://gitlab.com/gitlab-org/cli/-/releases/v1.135.0)
* [Repo gitlab-org/cli](https://gitlab.com/gitlab-org/cli)

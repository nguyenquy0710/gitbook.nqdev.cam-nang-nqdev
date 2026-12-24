---
description: >-
  Tham khảo đầy đủ các option và subcommand của lệnh `claude --help` trong
  Claude Code: cách chạy, model, quyền, context, session và debug.
---

# Tham khảo `claude --help` — Tùy chọn và lệnh con

Lệnh `claude --help` (hoặc `claude -h`) in ra toàn bộ tuỳ chọn của CLI Claude Code: từ cách khởi động session, chọn model, quản lý quyền, context window cho đến debug và các subcommand. Bài này tổng hợp lại theo nhóm để dễ tra cứu khi cần.

{% hint style="info" %}
Phiên bản CLI có thể thay đổi; luôn kiểm tra lại bằng `claude --version` và `claude --help` trên máy của bạn. Bài biên soạn dựa trên CLI hiện tại.
{% endhint %}

## Cách chạy cơ bản

| Lệnh / Option | Tác dụng |
| --- | --- |
| `claude` | Mở interactive session (mặc định). |
| `claude "prompt"` | Mở session với prompt ban đầu. |
| `-p, --print` | One-shot: chạy prompt rồi thoát, in kết quả (dùng cho pipe/CI). |
| `-c, --continue` | Tiếp tục session gần nhất trong thư mục hiện tại. |
| `-r, --resume [value]` | Resume session theo ID/tên, hoặc chọn từ list. |
| `--session-id <uuid>` | Dùng session ID cụ thể. |
| `--fork-session` | Khi resume, tạo session ID mới thay vì reuse. |
| `-n, --name <name>` | Đặt tên session (hiện trong prompt box, picker, terminal title). |
| `-w, --worktree [name]` | Tạo git worktree cho session. |
| `--bg, --background` | Chạy session ở background, trả về id. |
| `--cloud [desc\|id\|url]` | Tạo/attach cloud session. |
| `--environment <id>` | Cloud session chạy trên self-hosted environment. |
| `--remote-control [name]` | Bật Remote Control cho session. |
| `--teleport [session]` | Resume teleport session. |
| `--from-pr [value]` | Resume session gắn với PR (number/URL). |
| `--desktop` | Mở trong Claude Desktop app. |
| `--ide` | Auto-connect IDE nếu có đúng 1 IDE. |
| `--chrome` / `--no-chrome` | Bật/tắt Claude in Chrome. |

{% hint style="warning" %}
Workspace trust dialog bị bỏ qua khi chạy non-interactive (`-p` hoặc stdout không phải TTY). Chỉ dùng trong thư mục bạn tin tưởng.
{% endhint %}

## Model và reasoning

| Option | Tác dụng |
| --- | --- |
| `--model <model>` | Model cho session. Dùng alias (`fable`, `opus`, `sonnet`, `haiku`) hoặc tên đầy đủ. |
| `--effort <level>` | Mức effort: `low`, `medium`, `high`, `xhigh`, `max`. |
| `--fallback-model <models>` | Chuỗi model fallback (phân cách bằng dấu phẩy) khi model chính bận/không available. |
| `--autocompact <auto\|tokens>` | Ngưỡng auto-compact context (`auto` hoặc ≥100k tokens). |
| `--max-budget-usd <amount>` | Giới hạn tiền API (chỉ với `--print`). |
| `--betas <betas...>` | Beta headers (chỉ API key users). |

## Quyền và bảo mật

| Option | Tác dụng |
| --- | --- |
| `--permission-mode <mode>` | Mode: `acceptEdits`, `auto`, `bypassPermissions`, `manual`, `dontAsk`, `plan`. |
| `--allowedTools, --allowed-tools <tools...>` | Allow list tool (ví dụ `"Bash(git *) Edit"`). |
| `--disallowedTools, --disallowed-tools <tools...>` | Deny list tool. |
| `--dangerously-skip-permissions` | Bỏ qua mọi permission check (chỉ sandbox). |
| `--allow-dangerously-skip-permissions` | Bật bypass như option, không bật mặc định. |
| `--restricted` | Mode hạn chế: bỏ Bash/PowerShell/WebFetch trừ khi `--tools` nêu tên; ignore user/project/local settings. |
| `--safe-mode` | Tắt mọi customization (CLAUDE.md, skills, plugins, hooks, MCP...) để troubleshoot. |
| `--bare` | Minimal mode: bỏ hooks/LSP/plugin sync/attribution/auto-memory/prefetch; auth chỉ qua `ANTHROPIC_API_KEY`. |
| `--permission-prompts <host\|none>` | Ai trả lời permission prompt với `--print` (mặc định `host`). |

## Input / Output và format

| Option | Tác dụng |
| --- | --- |
| `--output-format <format>` | `text` (mặc định), `json`, `stream-json` (chỉ `--print`). |
| `--input-format <format>` | `text` (mặc định) hoặc `stream-json` (chỉ `--print`). |
| `--json-schema <schema>` | JSON Schema validate structured output (chỉ `--print`). |
| `--include-partial-messages` | Include chunk partial (chỉ `--print` + `stream-json`). |
| `--include-hook-events` | Include hook lifecycle events trong output stream. |
| `--replay-user-messages` | Re-emit user messages từ stdin (chỉ `stream-json`). |
| `--ax-screen-reader` | Output thân thiện screen reader (text phẳng). |

## Context và system prompt

| Option | Tác dụng |
| --- | --- |
| `--add-dir <directories...>` | Thêm thư mục Claude được truy cập. |
| `--system-prompt <prompt>` | System prompt dùng cho session. |
| `--system-prompt-snapshot <on\|off>` | Snapshot system prompt một lần và reuse. |
| `--append-system-prompt <prompt>` | Thêm text vào cuối default system prompt. |
| `--exclude-dynamic-system-prompt-sections` | Tách phần per-machine khỏi system prompt (cải thiện cache reuse). |
| `--tools <tools...>` | Built-in tools available: `""` (none), `default`, hoặc tên tool. |
| `--mcp-config <configs...>` | Load MCP servers từ JSON file/string. |
| `--strict-mcp-config` | Chỉ dùng MCP từ `--mcp-config`, ignore các config khác. |
| `--file <specs...>` | Download file at startup (`file_id:relative_path`). |

## Session nâng cao

| Option | Tác dụng |
| --- | --- |
| `--no-session-persistence` | Không lưu session (chỉ `--print`). |
| `--tmux` | Tạo tmux session cho worktree (cần `--worktree`). |
| `--plugin-dir <path>` | Load plugin từ thư mục/zip cho session này. |
| `--plugin-url <url>` | Fetch plugin zip từ URL cho session này. |
| `--prompt-suggestions [value]` | Bật prompt suggestions. |
| `--brief` | Bật tool SendUserMessage. |
| `--forward-subagent-text` | Forward subagent text/thinking (chỉ `--print` + `stream-json`). |
| `--disable-slash-commands` | Tắt mọi skills và commands. |

## Debug và 기타

| Option | Tác dụng |
| --- | --- |
| `-d, --debug [filter]` | Bật debug mode, lọc category (ví dụ `--debug=hooks,mcp`). |
| `--debug-file <path>` | Ghi debug log ra file (tự bật debug mode). |
| `--verbose` | Override verbose setting. |
| `-v, --version` | In phiên bản. |
| `-h, --help` | Hiển thị help. |

## Subcommands

| Lệnh | Tác dụng |
| --- | --- |
| `agents [options]` | Quản lý background agents. |
| `attach <id\|name>` | Mở background session trong terminal. |
| `auth` | Quản lý xác thực. |
| `auto-mode` | Inspect/reset auto mode config. |
| `doctor` | Kiểm tra health cài đặt. |
| `gateway [options]` | Enterprise auth/telemetry gateway. |
| `import [source]` | Import config từ agent khác. |
| `install [target]` | Cài native build (`stable`, `latest`, hoặc version). |
| `logs <id>` | Log của background session. |
| `mcp` | Cấu hình và quản lý MCP servers. |
| `plugin\|plugins` | Quản lý plugins. |
| `purge [path]` | Xoá data project (transcripts, tasks, history). |
| `respawn [id]` | Restart background session. |
| `rm <id>` | Remove background session (giữ conversation). |
| `setup-token` | Long-lived auth token (cần subscription). |
| `stop\|kill <id>` | Stop background session. |
| `ultrareview [target]` | Cloud multi-agent code review của branch/PR. |
| `update\|upgrade` | Kiểm tra và cài update. |
| `accept-program [path]` | Cho phép Claude Code chạy program đã di chuyển/cài mới. |

## Mẹo sử dụng

- Dùng `-p` kết hợp pipe để tự động hoá: `git diff | claude -p "Review this patch"`.
- Dùng `--allowedTools` để scope quyền khi chạy non-interactive: `--allowedTools "Read,Grep,Glob"`.
- Dùng `--bare` khi cần deterministic output trong CI (bỏ qua CLAUDE.md và hooks).
- Dùng `--safe-mode` để troubleshoot khi config bị hỏng.
- Kiểm tra version: `claude --version`; kiểm tra health: `claude doctor`.

## Tài liệu tham khảo

* [Claude Code CLI Reference](https://docs.claude.com/en/docs/claude-code/cli-reference)
* [Claude Code Commands Docs](https://code.claude.com/docs/en/commands)
* [Các lệnh Claude Code hữu ích nhất cho lập trình viên](lenh-claude-code-huu-ich-nhat-cho-lap-trinh-vien.md)
* [Hướng dẫn cài đặt và bắt đầu với Claude Code](huong-dan-cai-dat-va-bat-dau-voi-claude-code.md)
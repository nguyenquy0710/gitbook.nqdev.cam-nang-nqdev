---
description: >-
  RustingStrata: engine inference LLM Rust thuần, chạy MoE lớn hơn VRAM trên
  CUDA/Vulkan, MTP speculative decoding và server OpenAI/Anthropic.
---

# RustingStrata: Engine inference LLM viết bằng Rust thuần, chạy model lớn hơn VRAM

**RustingStrata** là một **inference engine viết bằng Rust thuần** dành cho **GGUF models**, tối ưu cho **MoE models không vừa VRAM**. Các expert không vừa VRAM chạy trên **CPU song song với GPU**, và vị trí expert thích nghi theo routing quan sát được. Không có C++, không có ggml: **CUDA kernels compile tại runtime** qua NVRTC (cudarc), và cùng kernel chạy trên **Vulkan** (`--backend vulkan`). Ngoài ra có **MTP speculative decoding** và **server tương thích OpenAI/Anthropic**.

Phiên bản hiện tại: **1.8.8**. Mã nguồn công khai tại [GitHub — RustingStudio/RustingStrata](https://github.com/RustingStudio/RustingStrata) (khoảng 1.2k stars, 177 forks), giấy phép **RustingStrata License 1.0**.

{% hint style="info" %}
Số liệu tham khảo tại thời điểm viết bài (12/2026): hiệu năng đo trên **RTX 3060 12GB** + Ryzen 5 7600X + 32GB RAM với Qwen3.6-35B-A3B. Dự án đang phát triển nhanh nên tính năng và con số có thể đã thay đổi — luôn đối chiếu repo/docs chính thức.
{% endhint %}

***

## Vì sao cần RustingStrata?

Các engine phổ biến thường giả định model vừa VRAM, hoặc offload nguyên block sang CPU rất chậm. RustingStrata đi theo hướng khác:

* **MoE-aware offloading:** chỉ expert không vừa VRAM chạy CPU, chạy song song với GPU work — không phải toàn bộ layer.
* **Adaptive expert placement:** quan sát routing thực tế để đặt expert hợp lý hơn thay vì cố định.
* **Pure Rust + runtime kernel compile:** CUDA kernels compile lúc chạy qua NVRTC, không build C++/ggml; cùng code chạy Vulkan.
* **MTP speculative decoding:** decode nhanh hơn đáng kể (lên đến ~160 tok/s với UD-Q2_K_XL).
* **Server sẵn dùng:** `--serve` tương thích OpenAI và Anthropic, có tool calls, image input (Qwen3-VL), prompt caching, nhiều GPU (RPC).

### Model được hỗ trợ

Qwen3, Qwen3-Next, Qwen3.5/3.6, Qwen3.8-Flash-Next, Qwen4-35B-A3B, MiniCPM5, Recursive Flint, Gemma 4, DeepSeek-V4.1-Flash, GLM-5.3-Flash, Hy4-flash, Inkling 2 Mini, Kolibri, GigaChat 4, Muse Glimmer 1.5, NemoChonk Nano, Kaze-T1, Ternary Bonsai 2. DeepSeek-V4.1-Flash và GLM-5.3-Flash cũng load được (CPU reference forward + GPU matvecs/expert cache).

***

## Hiệu năng tham chiếu

### Decode / Prefill (Qwen3.6-35B-A3B, RTX 3060 12GB)

| Chỉ số | RustingStrata | llama.cpp |
| --- | --- | --- |
| UD-Q5_K_M (25.2 GiB), decode sau prompt 4K | **80.5 tok/s** | 64.4 |
| UD-Q5_K_M, prefill prompt 4K | **1530 tok/s** | 1118–1122 |
| UD-Q2_K_XL (11.7 GiB), decode sau prompt 4K | **113.4 tok/s** | 66.5 |
| UD-Q2_K_XL, prefill prompt 4K | 2216 tok/s | ~2236 |

Với **MTP speculative decoding**: 108 tok/s (UD-Q3_K_M), lên đến 160 tok/s (UD-Q2_K_XL).

### Nhiều người dùng đồng thời (`serve --parallel N`)

Total decode tok/s trên cùng máy, N chat stream song song, 128 token trả lời, greedy.

| Clients | Qwen3-4B RustingStrata (Q4_K_M) | Qwen3-4B vLLM 0.33 (bf16) | Qwen3.6-35B-A3B UD-Q5_K_M RustingStrata |
| ---: | ---: | ---: | ---: |
| 1 | 91.3 | 36.7 | 49.0 |
| 4 | 228.1 | 139.9 | 88.9 |
| 16 | 799.0 | 520.1 | 100.7 |
| 64 | 1698 | 1688–1765 | 129.3 |

{% hint style="warning" %}
vLLM chạy bf16 weights còn RustingStrata chạy Q4_K_M, nên cột Qwen3-4B không cùng điều kiện. File MoE 27GB không vừa card 12GB nên vLLM không chạy được trên đó.
{% endhint %}

***

## Yêu cầu GPU

`--gpu` chọn CUDA nếu load được, không thì Vulkan. `--backend cuda|vulkan|hip` chọn rõ ràng.

{% tabs %}
{% tab title="CUDA" %}
* NVIDIA driver kèm thư viện **NVRTC**.
* Kiến trúc: Pascal (sm_61), Volta (sm_70), Turing (sm_75), Ampere trở lên (sm_80+).
* Lần chạy CUDA đầu tiên compile kernel (~15s) rồi cache.
* CUDA 13 bỏ Pascal/Volta → P40/V100 cần toolkit 12.x. Maxwell và cũ hơn dùng Vulkan.
* NVRTC tìm theo tên: `libnvrtc.so` hoặc `nvrtc64_130_0.dll`/`nvrtc64_120_0.dll` trên Windows. `STRATA_NVRTC` chỉ file khác. Không có NVRTC → fallback Vulkan.
{% endtab %}
{% tab title="Vulkan" %}
* Driver Vulkan 1.3 với int8/16/64 và subgroup size 32 hoặc fixed 64.
* `shaderFloat64` dùng khi có; không có (Intel Arc) chạy FP64-free kernel variants — xem `docs/INTEL_ARC.md`.
* Driver thiếu feature bị từ chối lúc start, liệt kê thiếu gì.
* User đã chạy Inkling 2 Mini trên Intel Arc B580 bằng Vulkan.
{% endtab %}
{% tab title="HIP (thử nghiệm)" %}
* ROCm runtime với hiprtc (`libamdhip64.so`, `libhiprtc.so`).
* Compile cho `gfx` target của card ở lần dùng đầu.
* Xem `docs/HIP.md` và `docs/AMD.md`. AMD chạy qua Vulkan; kỳ vọng gặp vấn đề.
{% endtab %}
{% endtabs %}

Danh sách GPU đã thử: `docs/SUPPORTED_GPUS.md`.

***

## Cài đặt

{% tabs %}
{% tab title="Windows" %}
```powershell
irm https://raw.githubusercontent.com/RustingStudio/RustingStrata/main/install.ps1 | iex
```
Cài vào `%LOCALAPPDATA%\Programs\RustingStrata`, thêm PATH, tạo shortcut Start menu.
{% endtab %}
{% tab title="Linux (x86_64)" %}
```bash
curl -fsSL https://raw.githubusercontent.com/RustingStudio/RustingStrata/main/install.sh | sh
```
Cài vào `~/.local/bin`.
{% endtab %}
{% tab title="Arch Linux" %}
```bash
yay -S rustingstrata-bin
```
{% endtab %}
{% tab title="Từ source" %}
```bash
# Rust 2024 edition; Windows cần Visual Studio C++ Build Tools
cargo build --release   # binary tại target/release/rustingstrata
```
{% endtab %}
{% endtabs %}

Binary cũng có trên [releases page](https://github.com/RustingStudio/RustingStrata/releases). Cập nhật: `rustingstrata update` (hoặc `--check`); `serve` in dòng khi có bản mới. Gói package manager cập nhật bằng package manager.

### Gỡ cài đặt

```bash
rm ~/.local/bin/rustingstrata           # AUR: yay -R rustingstrata-bin
rm -r ~/.cache/rusting_strata           # kernels, calibration, expert profiles
rm -r ~/.local/share/rusting_strata     # model đã tải, usage stats
```

Windows (PowerShell):

```powershell
Remove-Item -Recurse "$env:LOCALAPPDATA\Programs\RustingStrata", "$env:LOCALAPPDATA\rusting_strata"
Remove-Item "$([Environment]::GetFolderPath('Programs'))\RustingStrata.lnk"
```

***

## Quick start

Chạy `rustingstrata` không tham số (hoặc double-click `rustingstrata.exe` trên Windows): start server tại `http://127.0.0.1:8080` và mở chat page. Chat page tải model từ Hugging Face và chuyển giữa các model trong thư mục models.

Mọi app nhận địa chỉ OpenAI-compatible đều dùng được `http://127.0.0.1:8080/v1` (Open WebUI, Jan, SillyTavern, code editor).

```bash
M=path/to/model.gguf

rustingstrata serve --gpu --open               # chat page; tải model
rustingstrata calibrate --model $M --dry-run   # xem trước calibrate sẽ đo gì
rustingstrata calibrate --model $M             # mỗi model+máy một lần: tìm setting nhanh nhất
rustingstrata chat --model $M --gpu            # --think false tắt thinking, --temp 0.7 sample
rustingstrata generate --model $M --gpu --prompt "Write a haiku about rivers." -n 128
rustingstrata serve --model $M --gpu --addr 127.0.0.1:8080
rustingstrata serve --model $M --gpu --pretty --graph --status-interval 250ms   # metrics + đồ thị tốc độ
rustingstrata bench --model $M --gpu --pp 512,4096 --tg 128
```

Không có `--gpu` thì model chạy CPU reference (chậm, dùng để kiểm tra). Máy không có GPU dùng được: `--fast-cpu`. DeepSeek, GLM, Hy4, Inkling 2 tự mở GPU. Kaze-T1 chạy CPU không cần flag.

{% hint style="info" %}
`rustingstrata interface` hỏi vài câu trong terminal, in lệnh tạo ra và chạy luôn — tiện cho người mới.
{% endhint %}

***

## Tính năng chính

* **Server OpenAI/Anthropic tương thích** (`--serve`): endpoint `/v1`, dùng với mọi client hiện có.
* **Tool calls** và **image input** (Qwen3-VL / Gemma 4 mmproj): `generate/chat --image`, serve nhận OpenAI `image_url` và Anthropic image blocks, có hoặc không `--gpu`.
* **Prompt caching** và **nhiều GPU** (RPC): chạy các layer đầu trên GPU máy khác — xem `docs/RPC.md`.
* **LoRA runtime abliteration**: áp adapter lên base model không re-quantize, không sửa GGUF trên disk, dùng F32 (lossless).
* **Calibration**: `rustingstrata calibrate` tìm setting nhanh nhất cho model+máy, ghi file cấu hình.
* **Chat page** tích hợp: tải model từ Hugging Face, chuyển model, metrics trực tiếp.

***

## License và credit

RustingStrata phát hành theo **RustingStrata License 1.0**. Bạn được dùng, sửa, phân phối — kể cả dịch vụ thương mại — với điều kiện **giữ license và credit Vasyl Trefilov** là tác giả gốc. **Không được bán RustingStrata chính nó.**

***

## Lưu ý quan trọng

* **Không phải GGUF nào cũng như nhau:** xem `docs/MODELS.md` cho GGUF types và ghi chú từng model.
* **CPU reference chậm:** chỉ dùng kiểm tra; production dùng `--gpu` hoặc `--fast-cpu`.
* **Kernel compile lần đầu:** CUDA ~15s, HIP theo `gfx` target — đừng nhầm với lỗi.
* **Intel Arc:** thiếu `shaderFloat64` nhưng có FP64-free variants — vẫn chạy được Vulkan.
* **Dự án còn trẻ, phát triển nhanh:** API/flags có thể đổi giữa các bản; luôn xem docs mới nhất.

***

## Tài liệu tham khảo

* [RustingStrata — website](https://rustingstudio.com/strata/)
* [Docs](https://rustingstudio.com/strata/docs/)
* [GitHub — RustingStudio/RustingStrata](https://github.com/RustingStudio/RustingStrata)
* [USAGE.md](https://github.com/RustingStudio/RustingStrata/blob/main/docs/USAGE.md) · [MODELS.md](https://github.com/RustingStudio/RustingStrata/blob/main/docs/MODELS.md) · [HOSTING.md](https://github.com/RustingStudio/RustingStrata/blob/main/docs/HOSTING.md) · [RPC.md](https://github.com/RustingStudio/RustingStrata/blob/main/docs/RPC.md)
* [CALIBRATION.md](https://github.com/RustingStudio/RustingStrata/blob/main/docs/CALIBRATION.md) · [BENCHMARKS.md](https://github.com/RustingStudio/RustingStrata/blob/main/docs/BENCHMARKS.md) · [SUPPORTED_GPUS.md](https://github.com/RustingStudio/RustingStrata/blob/main/docs/SUPPORTED_GPUS.md)
* [VISION.md](https://github.com/RustingStudio/RustingStrata/blob/main/docs/VISION.md) · [LORA.md](https://github.com/RustingStudio/RustingStrata/blob/main/docs/LORA.md) · [ROADMAP.md](https://github.com/RustingStudio/RustingStrata/blob/main/ROADMAP.md)
* [Releases](https://github.com/RustingStudio/RustingStrata/releases)
* [RustingStrata License 1.0](https://github.com/RustingStudio/RustingStrata/blob/main/LICENSE.md)
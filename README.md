# Depth Anything V2

简体中文 · [English](README.en.md)

## 简介

用 Depth Anything V2 从单张图像估计场景中各处的相对远近。

**主要功能**

- 从单张图像估计相对深度
- 支持自动精度选择及 BF16、FP16、FP32
- 以 `IMAGE` 输出深度图，便于预览或接入控制模型

<details>
<summary>常用参数的可选值</summary>

- [DownloadAndLoadDepthAnythingV2Model](#node-2) · `precision`  
  `auto` · `bf16` · `fp16` · `fp32`

</details>

<a name="catalog"></a>

[查看全部 2 个节点及接线图](#ports)

## 示例

<details>
<summary>从单张照片估计相对深度</summary>

相关节点　[DownloadAndLoadDepthAnythingV2Model](#node-2) · [Depth Anything V2](#node-1)

![从单张照片估计相对深度](docs-cn/art/workflow.svg)

![DownloadAndLoadDepthAnythingV2Model 接线图](docs-cn/art/node-002.svg)

</details>

## ComfyUI 工作流

在画布上添加 [DownloadAndLoadDepthAnythingV2Model](#node-2)。

载入模型后接入单张照片，生成表示场景相对远近的深度图。先预览主体与背景的分界，再用它控制构图或分层处理前后景。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-depthanythingv2-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Depth Anything V2`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>Depth Anything V2</summary>

工作流标识 `DepthAnything_V2`　·　菜单 `DepthAnythingV2`

![Depth Anything V2 · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `da_model` | `DAMODEL` | — |
| 必填 | `images` | `IMAGE` | 图像批次 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

</details>

<a name="node-2"></a>

<details>
<summary>DownloadAndLoadDepthAnythingV2Model</summary>

工作流标识 `DownloadAndLoadDepthAnythingV2Model`　·　菜单 `DepthAnythingV2`

![DownloadAndLoadDepthAnythingV2Model · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `COMBO` | 下拉选项 |
| 可选 | `precision` | `COMBO` | `auto` / `bf16` / `fp16` / `fp32` |
| 输出 1 | `da_v2_model` | `DAMODEL` | — |

</details>

---

[打包说明](PACKAGING.md)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-depthanythingv2-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-DepthAnythingV2](https://github.com/kijai/ComfyUI-DepthAnythingV2) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`3` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `1` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>

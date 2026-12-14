<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Depth Anything V2 · 从单张照片估计场景的相对深度"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a></p>

用 Depth Anything V2 从单张图像估计场景中各处的相对远近。加载模型后将照片转成深度图，可用于深度控制或前后景分层。

## 使用示例

![加载深度模型 → 接入场景照片 → 估计相对深度 → 预览前后景层次](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.6**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-depthanythingv2-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Depth Anything V2**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Depth Anything V2](#node-1) | `DepthAnything_V2` | 2 / 0 | `IMAGE` |
| [DownloadAndLoadDepthAnythingV2Model](#node-2) | `DownloadAndLoadDepthAnythingV2Model` | 1 / 1 | `DAMODEL` |

<a name="node-1"></a>

### Depth Anything V2

工作流标识 `DepthAnything_V2`　·　菜单 `DepthAnythingV2`

![Depth Anything V2 · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `da_model` | `DAMODEL` | — |
| 必填 | `images` | `IMAGE` | 图像批次 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-2"></a>

### DownloadAndLoadDepthAnythingV2Model

工作流标识 `DownloadAndLoadDepthAnythingV2Model`　·　菜单 `DepthAnythingV2`

![DownloadAndLoadDepthAnythingV2Model · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `COMBO` | 下拉选项 |
| 可选 | `precision` | `COMBO` | `auto` / `bf16` / `fp16` / `fp32` |
| 输出 1 | `da_v2_model` | `DAMODEL` | — |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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

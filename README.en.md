# Depth Anything V2

[简体中文](README.md) · English

## About

Estimate relative depth from a single image with Depth Anything V2 and use the resulting map for depth guidance or compositing.

**Features**

- Estimate relative depth from a single image
- Select precision automatically or use BF16, FP16 or FP32
- Return an `IMAGE` depth map for previews or ControlNet

<details>
<summary>Supported options for common parameters</summary>

- [DownloadAndLoadDepthAnythingV2Model](#node-2) · `precision`  
  `auto` · `bf16` · `fp16` · `fp32`

</details>

<a name="catalog"></a>

[Browse all 2 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Estimate relative depth from a photo</summary>

Nodes · [DownloadAndLoadDepthAnythingV2Model](#node-2) · [Depth Anything V2](#node-1)

![Estimate relative depth from a photo (Chinese diagram)](docs-cn/art/workflow.svg)

![DownloadAndLoadDepthAnythingV2Model wiring diagram](docs-cn/art/node-002.svg)

</details>

## ComfyUI workflow

Start with [DownloadAndLoadDepthAnythingV2Model](#node-2).

1. Load the depth model.
2. Connect a scene photo.
3. Estimate the relative depth.
4. Inspect foreground and background separation.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-depthanythingv2-offline@1.0.6 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Depth Anything V2`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>Depth Anything V2</summary>

Workflow ID `DepthAnything_V2` · Menu `DepthAnythingV2`

![Depth Anything V2 · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `da_model` | `DAMODEL` | — |
| Required | `images` | `IMAGE` | Image batch |
| Output 1 | `image` | `IMAGE` | Image batch |

</details>

<a name="node-2"></a>

<details>
<summary>DownloadAndLoadDepthAnythingV2Model</summary>

Workflow ID `DownloadAndLoadDepthAnythingV2Model` · Menu `DepthAnythingV2`

![DownloadAndLoadDepthAnythingV2Model · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `COMBO` | Dropdown |
| Optional | `precision` | `COMBO` | `auto` / `bf16` / `fp16` / `fp32` |
| Output 1 | `da_v2_model` | `DAMODEL` | — |

</details>

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)

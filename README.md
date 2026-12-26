# MOSS-Image 本地生图部署文档（AMD RDNA4 / 16 GB 显存实战版）

本文档介绍在 **Windows + AMD Radeon RX 9060 XT（16 GB 显存）** 环境下部署 **ComfyUI + MOSS-Image + DualHead-Dragon（Qwen3.5 GGUF）** 文生图工作流的完整配置、模型选型、节点参数与避坑指南。

文中目录均使用占位符（如 `<ComfyUI_DIR>`、`<MODELS_DIR>`、`<OUTPUT_DIR>`），可直接按个人安装位置映射；本仓库附带可直接导入的脱敏工作流模板 [`workflows/MOSS_Image_DualHead_Dragon.json`](./workflows/MOSS_Image_DualHead_Dragon.json) 以及 **14 张实测样张与完整提示词** [`SAMPLES.md`](./SAMPLES.md)。

---

## 1. 参考硬件与软件环境

### 1.1 硬件基线
* **操作系统**：Windows 11 64-bit
* **CPU**：14 核 20 线程桌面处理器（如 Intel Core i5-13600KF，支持 AVX2 / FMA3）
* **系统内存**：32 GB RAM
* **GPU**：AMD Radeon RX 9060 XT（16 GB VRAM，RDNA4 架构，LLVM 目标 `gfx1200`）

### 1.2 核心软件与依赖版本
* **ComfyUI**：`v0.50.0`
* **Python**：`3.13.12`（64-bit）
* **PyTorch / ROCm**：
  * `torch 2.15.0+rocm10.2.0`（HIP `7.17`）
  * `torchvision 0.29.2+rocm10.2.0`
  * `torchaudio 2.11.1+rocm10.2.0`
* **注意力与加速组件**：
  * `comfy-kitchen 0.2.45`（推荐默认注意力后端）
  * `comfy-aimdo 0.6.2`
  * `triton-windows 3.9.0.post30`
  * `sageattention 2.2.0`（可选备用注意力后端）
* **前端与基础依赖**：
  * `comfyui-frontend-package 1.62.3`
  * `comfyui-workflow-templates 0.11.145`
  * `comfyui-embedded-docs 0.5.21`
  * `comfyui-manager 4.7`
  * `numpy 2.5.4` · `safetensors 0.8.0`

---

## 2. 启动参数与环境配置

### 2.1 推荐启动参数
```text
--enable-manager --use-ck-attention
```
* 如需切换为 SageAttention 后端，将 `--use-ck-attention` 替换为 `--use-sage-attention`（使用前需确保已安装对应 `gfx12` 编译版本的 `sageattention`）。

### 2.2 推荐环境变量
```text
PYTHONUNBUFFERED=1
PYTORCH_HIP_ALLOC_CONF=expandable_segments:True
HSA_ENABLE_SDMA=1
```

### 2.3 多实例共享模型配置（可选）
若将模型集中存放在独立目录 `<MODELS_DIR>`，可在 ComfyUI 启动时通过 `--extra-model-paths-config <CONFIG_YAML>` 挂载：

```yaml
moss_shared:
    base_path: <MODELS_DIR>
    diffusion_models: diffusion_models
    text_encoders: text_encoders
    vae: vae
```

---

## 3. 必需自定义节点

放置在 `<ComfyUI_DIR>/custom_nodes/` 目录下：

| 节点插件 | 是否必需 | 说明 |
| :--- | :--- | :--- |
| **`ComfyUI-DualHead-Dragon`** | **必需** | 用于加载 Qwen3.5 混合架构（Hybrid SSM / GatedDeltaNet）的 GGUF 文本编码器，提供 `DualHeadDragonLoader` 节点 |
| `ComfyUI-Manager` | 可选 | 方便管理插件与更新 |

### DualHead-Dragon Windows 构建与运行要点
1. **编译环境**：使用 Visual Studio 2022 C++ Build Tools 按插件自带的 `build.py --backend cpu` 构建，产出 `llama.dll`、`dh_spec.dll`、`ggml*.dll`、`mtmd.dll` 等动态库（构建过程中会自动应用 `0001` 至 `0003` 补丁）。
2. **Vulkan 加速（可选）**：若不安装完整 Vulkan SDK，可将预编译 Windows Vulkan 版 `llama.cpp` 中的 `ggml-vulkan.dll` 等后端库放入插件 `dh_llama/lib/` 目录（保留自编带补丁的 `llama.dll` 与 `dh_spec.dll`），即可在 `vram_mode = "auto"` 时启用 AMD GPU Vulkan 加速。
3. **OpenMP 冲突处理**：PyTorch ROCm 与 `llama.cpp` 同时加载两套 OpenMP 运行时可能触发 `OMP: Error #15`，在插件 `dh_llama/__init__.py` 头部注入以下配置即可解决：
   ```python
   import os
   os.environ["KMP_DUPLICATE_LIB_OK"] = "TRUE"
   ```

---

## 4. 模型文件清单与目录结构

所有模型统一放置在 `<MODELS_DIR>/`（或 `<ComfyUI_DIR>/models/`）对应子目录中：

```text
<MODELS_DIR>/
├── diffusion_models/
│   ├── moss_image_sft_int8_convrot.safetensors        # 约 5.04 GB（16 GB 显存主力推荐）
│   └── moss_image_sft_bf16.safetensors                # 约 9.47 GB（全精度 SFT，按需选用）
├── text_encoders/
│   ├── moss-te-heretic-dhq-K-4.7G.gguf                # 约 4.42 GB（K 系列 GGUF 黄金选型）
│   └── qwen3.5_9b_uncensored_fp8_e4m3fn.safetensors   # 约 8.77 GB（可选全量 FP8，16 GB 显存慎用）
└── vae/
    └── flux2-vae.safetensors                          # 约 320.6 MB（MOSS-Image 完整精度 VAE）
```

### 4.1 16 GB 显存预算与组合选型建议
Windows 桌面与前端进程通常会占用约 `1.5 至 2.0 GB` 显存，实际留给 ComfyUI 的安全显存约为 **`13.5 至 14.0 GB`**：

| 组合方案 | 显存占用（底模 + 编码器） | 表现说明 |
| :--- | :--- | :--- |
| **`int8_convrot` + `K-4.7G.gguf`（`cpu_resident`）** | **`5.04 GB` + `0 MB`** | **最稳推荐**：编码器常驻约 `4.5 GB` 系统内存，彻底消除显存触顶与 PCIe 换页，连跑极稳 |
| `int8_convrot` + `K-4.7G.gguf`（`auto` Vulkan） | `5.04 GB` + 约 `4.5 GB` | 编码速度极快，适合显存余量充足或高分辨率单图场景 |
| `int8_convrot` + `qwen3.5_9b_fp8` | `5.04 GB` + `8.77 GB` ≈ `13.8 GB` | **不推荐**：容易触顶 16 GB 显存红线，每次修改提示词都会触发 PCIe 全量换页，出图耗时翻倍 |

---

## 5. 默认文生图工作流配置

直接将本仓库的 [`workflows/MOSS_Image_DualHead_Dragon.json`](./workflows/MOSS_Image_DualHead_Dragon.json) 拖入 ComfyUI 窗口，或放入 `<ComfyUI_DIR>/user/default/workflows/` 目录后从工作流菜单加载即可。

### 5.1 节点拓扑图

```mermaid
flowchart LR
  U["UNETLoader (MOSS INT8)"] --> K["KSampler (euler / simple)"]
  T["DualHeadDragonLoader (K-4.7G / cpu_resident)"] --> P["CLIPTextEncode (Positive)"]
  T --> N["CLIPTextEncode (Negative 空)"]
  P --> K
  N --> K
  R["ResolutionSelector (可选 / 16px 对齐)"] --> L["EmptyFlux2LatentImage"]
  L --> K
  K --> D["VAEDecode"]
  V["VAELoader (flux2-vae)"] --> D
  D --> S["SaveImage (<OUTPUT_DIR>)"]
```

### 5.2 逐节点参数对照

| 节点类型 | 关键参数 | 推荐值 |
| :--- | :--- | :--- |
| `UNETLoader` | `unet_name` | `moss_image_sft_int8_convrot.safetensors` |
| `UNETLoader` | `weight_dtype` | `default` |
| `DualHeadDragonLoader` | `gguf` | `moss-te-heretic-dhq-K-4.7G.gguf` |
| `DualHeadDragonLoader` | `mmproj` / `encode_lora` | `none` / `none`（`encode_lora_strength = 1.0`） |
| `DualHeadDragonLoader` | `type` | `moss_image` |
| `DualHeadDragonLoader` | `n_ctx` / `n_ubatch` | `32768` / `1024` |
| `DualHeadDragonLoader` | `vram_mode` | `cpu_resident`（零显存常驻，其他工作流保持 `auto` 互不干扰） |
| `CLIPTextEncode`（正向） | `text` | 中/英文自然语言提示词 |
| `CLIPTextEncode`（负向） | `text` | `""`（官方默认留空） |
| `EmptyFlux2LatentImage` | `width` / `height` / `batch_size` | 按 **16 像素对齐**（如 `1024×1024`、`1280×720`、`720×1280`），`batch_size = 1` |
| `KSampler` | `sampler_name` / `scheduler` | `euler` / `simple` |
| `KSampler` | `steps` / `cfg` / `denoise` | `25`（预览）或 `50`（高清基准） / `3.0` / `1.0` |
| `VAELoader` | `vae_name` | `flux2-vae.safetensors` |
| `SaveImage` | `filename_prefix` | `images/MOSS-Image-DualHead`（输出至 `<OUTPUT_DIR>`） |

### 5.3 采样参数基准对照

| 参数 | 快速预览 / 抽卡推荐 | 官方高清基准 | 说明 |
| :--- | :--- | :--- | :--- |
| `sampler_name` | `euler` | `euler` | 与 Flow-Matching 架构原生匹配，画面锐利无随机布朗噪点 |
| `scheduler` | `simple` | `simple` | 契合模型内置 shift 调度逻辑 |
| `cfg` | `3.0` | `3.0`（安全区间 `3.0 至 6.0`） | 兼顾对比度与色彩自然度 |
| `steps` | `25` | `50` | 25 步用于快速验证构图与多候选抽卡；50 步用于最终细节收敛 |

---

## 6. 实测性能参考

在本文档参考硬件上，采用 `moss_image_sft_int8_convrot.safetensors` + `moss-te-heretic-dhq-K-4.7G.gguf`（`cpu_resident`）+ `flux2-vae.safetensors`，配置 `1280×720`、`euler` + `simple`、`cfg 3.0`、`25 steps`、`--use-ck-attention`：

* **首张（含模型冷加载与编码器初始化）**：约 **`49.4 秒`**
* **热显存稳态（连续出图）**：每张约 **`28.6 至 29.4 秒`**（均值约 `29.1 秒/张`）
* **批量出图（9 张不同提示词）**：总耗时约 **`5 分钟`**（单次热会话，编码器与底模全程常驻零重复读盘）
* **实测图集与提示词**：查看 [`SAMPLES.md`](./SAMPLES.md)（含 14 张 1280×720 原始样张、完整中英文提示词与可复现 PNG 元数据）

---

## 7. 常见报错与避坑指南

1. **`ValueError: Unexpected text model architecture type in GGUF file: 'qwen35'`**
   * 原因：使用了普通 `ComfyUI-GGUF` 节点的 `CLIPLoaderGGUF`。
   * 解决：改用 **`ComfyUI-DualHead-Dragon`** 的 `DualHeadDragonLoader` 节点（`type` 选 `moss_image`），或改用 `.safetensors` 编码器。
2. **GGUF 编码器生成变慢 / 卡在 CPU 反量化**
   * 原因：选用了 `IQ` 系列非线性网格量化权重（ROCm Windows 环境缺少对应 GPU 算子）。
   * 解决：一律选用 **`K` 系列**量化（如 `K-4.7G` / `Q4_K_M`）。
3. **`OMP: Error #15: Initializing libomp.dll, but found libomp140.x86_64.dll already initialized`**
   * 原因：PyTorch ROCm 与 `llama.cpp` 的 OpenMP 运行时冲突。
   * 解决：在 `DualHead-Dragon` 的 `dh_llama/__init__.py` 顶部添加 `os.environ["KMP_DUPLICATE_LIB_OK"] = "TRUE"`。
4. **切到 `--use-sage-attention` 后带权重提示词耗时暴增数十倍**
   * 原因：ComfyUI `comfy/ldm/modules/attention.py` 反射检测 `sageattn` 的 `**kwargs` 参数时，可能将 `SAGE_ATTENTION_SUPPORTS_MASK` 误判为 `False`，导致静默降级至 PyTorch Math Attention。
   * 解决：升级或检查后确认 `SAGE_ATTENTION_SUPPORTS_MASK = True`（使用 `--use-ck-attention` 时不受此问题影响）。
5. **改一次提示词就卡顿 30 至 40 秒**
   * 原因：使用了 `8.77 GB` FP8 编码器导致 16 GB 显存触顶、触发 PCIe 权重来回倒换。
   * 解决：切换回 `moss-te-heretic-dhq-K-4.7G.gguf` 并设 `vram_mode = "cpu_resident"`。
6. **高分辨率或自定义比例报错**
   * 原因：MOSS-Image 使用 `EmptyFlux2LatentImage`（16x 潜空间）。
   * 解决：确保 `width` 与 `height` 均为 **16 的整数倍**（如 `1024×1024`、`1280×720`、`720×1280`）。
7. **不要将 ComfyUI `temp` 目录设为符号链接（Junction）**
   * 原因：启动清理临时目录时调用 `shutil.rmtree()`，在 Windows 上对 Junction 操作会直接报错崩溃。`temp` 必须保持为物理独立目录。

---

## 8. 部署完成自检清单

* [ ] ComfyUI 可通过 `--use-ck-attention` 正常启动且日志识别到 `AMD Radeon RX 9060 XT`
* [ ] 节点列表中可正常搜索到 `DualHeadDragonLoader` 与 `EmptyFlux2LatentImage`
* [ ] 三个核心模型文件均能被对应加载节点识别（`moss_image_sft_int8_convrot.safetensors`、`moss-te-heretic-dhq-K-4.7G.gguf`、`flux2-vae.safetensors`）
* [ ] 运行 `1280×720`、`25 steps`、`euler/simple`、`cfg 3.0`、`vram_mode = "cpu_resident"`，第二张图稳定在约 `30 秒` 内出图且无显存换页日志

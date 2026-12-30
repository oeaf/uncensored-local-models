# 28 · Qwen-Image-2.1-Uncensored-Omni-Quantized（chatrlabs）

- **类型**：图像生成+图像编辑（生图无审查第六款；rank-128 Omni adapter 以强度 1.0 合并进基座后量化，文生图与局部改图同一权重）
- **基座**：Qwen/Qwen-Image-2.1
- **下载量**：2,014,293（HF API 近 30 天，实查 2026-12-30，本库生图类最高）；Likes 2,604；仓建于 2025-11-03，最后更新 2026-12-21（Omni v0.2 于 2026-12-20 发布）
- **许可证**：other（qwen-research，Qwen Research License，研究用途、非商用）
- **来源帖**：@MagNornsX 2026-12-29 帖
- **原页**：https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized

## 是什么

一个权重同时做文生图和局部改图：改图时保持画面其他部分不变，不用来回切模型。v0.2（2026-12-20）主打人体结构更自然、更听提示词，共 13 个合并量化档，配套 4 步/8 步 Turbo LoRA 与 6 套 ComfyUI v0.2 工作流（文生图、改图各有 35/8/4 步版）。作者开源了评测代码与基准（github.com/chatrlabs/omni-eval），自测各量化档与 BF16 原版画质差 1 分以内——作者口径，本库未下载未实测。

## 文件与硬件（v0.1 档位表，v0.2 同规格）

| 档位 | 大小 | 说明 |
|---|---|---|
| GGUF Q4_K_M | 4.47 GB | 日用首选，ComfyUI 与 Diffusers 通用，体积/画质最均衡 |
| NF4（bitsandbytes） | 3.67 GB | 最小起步档，仅 Diffusers |
| GGUF Q8_0 | 7.69 GB | 显存充裕拉满 |
| BF16 | 14.23 GB | 最高保真 |
| Turbo LoRA（8 步/4 步） | 约 0.67 GB | 挂上从 35 步压到 8 步或 4 步，作者自测快 6–7 倍 |

注意：仓库只有转换器（transformer）单文件，文本编码器（Qwen3-VL-8B）与 VAE 需从原版 Qwen-Image-2.1 或 Comfy-Org 仓库另下。ComfyUI 需 0.39.0 以上（原生 TextEncodeQwenImage21 等节点）。已知坑（作者自报）：NVFP4 档画质明显低一截；INT8（bitsandbytes）档文生图出黑图/噪声、只能改图；VAE tiling 要关，否则出竖色条纹。

## 与库内同类的区别

- 第 7 名 Qwen-Image-2.1-Turbo（AtomicChat）：同基座 GGUF 整模、Apache-2.0 可商用，但只文生图；本款文生+改图合一、下载量约为其 3 倍，代价是非商用许可。
- 第 25 名 Noct-Q（Noctaluna）：同基座写实向 INT8 7.3GB 单文件；本款档位更全（3.67GB 起）、带改图与 Turbo 加速，同为 qwen-research 非商用。
- 第 26 名 Searing Krea-2 NSFW / 第 15 名 PornMaster Krea2：Krea-2 基座，只文生图；本款 Qwen 基座且能改图，提示词习惯不同。
- 第 14 名 Moss-image LoRA：LoRA+约 27GB 合并全量，云端向；本款 Q4 档 4.47GB 本地消费级显卡即可试。

## 注意

- qwen-research 非商用许可：做抖音小游戏素材等商用场景不能直接用其产出，选型时先看这一条。
- 成人向无审查模型，生成内容的使用与传播责任在使用者。
- 下载量为 HF 近 30 天口径，与第 15 名 Civitai 累计口径不可直接横向比。

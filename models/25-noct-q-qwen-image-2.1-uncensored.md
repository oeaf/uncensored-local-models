# 25 · Noct-Q-Uncensored-Qwen-Image-2.1（Noctaluna）

- **类型**：图像生成（生图无审查第四款；写实摄影向，成人向能力烘入权重）
- **基座**：Qwen/Qwen-Image-2.1（merge 关系，transformer 权重已修改）
- **下载量**：292,470（HF API 近 30 天，实查 2026-12-25）；Likes 886；仓建于 2026-09-28
- **许可证**：other（qwen-research，Qwen Research License Agreement）——**仅限非商业用途**
- **来源帖**：@DailyAIObserver 2026-12-25
- **原页**：https://huggingface.co/Noctaluna/Noct-Q-Uncensored-Qwen-Image-2.1

## 是什么

Qwen-Image-2.1 的社区无审查衍生版，主打写实摄影：不用额外 LoRA、开箱直接出无审查写实图，成人向能力做进权重。同套文件也能走 ComfyUI 的 Qwen Image 2.1 编辑模板做图像编辑。作者称强项包括日光/闪光/夜景全身写实、招牌标签文字可读、动漫与绘画插画；提示词用完整句子（像照片说明：镜头类型、人物、动作、地点、光线、构图），不用标签堆叠、无触发词。

## 文件与硬件

| 文件 | 大小 | 说明 |
|---|---|---|
| `NoctQ_V4_int8_convrot.safetensors` | 7.3 GB | V4 现行版，8–12GB 显卡，ComfyUI 0.37+，核心节点即可 |
| `NoctQ_V3_base_int8_convrot.safetensors` | 7.3 GB | V3 旧版 |
| `NoctQ_V4_workflow.json` | — | 拖进 ComfyUI 的现成工作流 |

模型放 `models/diffusion_models`；另需自备文本编码器 `qwen3vl_8b_int8_convrot.safetensors`（Comfy-Org/Qwen-Image-2.1，放 `models/text_encoders`）与 VAE `qwen_image_2.1_vae_bf16.safetensors`（放 `models/vae`）。推荐参数：25 步、euler、simple、cfg 3 带工作流内负面提示词；cfg 1 约快一倍但忽略负面提示词；1024×1536 竖图效果好。int4/fp8/bf16/fp16 等其他档位与完整图库在 Civitai（Noct Q）。

## 与库内同类的区别

- 第 7 名 Qwen-Image-2.1-Turbo-Uncensored（AtomicChat）：同基座的 GGUF 量化整模，Apache-2.0；本款是 int8 convrot 单文件 + ComfyUI 工作流，非商用许可，写实/成人向定位更明确。
- 第 14 名 Moss-image LoRA：LoRA + 约 27GB 合并全量，云端向；本款 7.3GB、8–12GB 显卡可本地跑，门槛低得多。
- 第 15 名 PornMaster Krea2：Krea 2 基座全量微调，量化档位最全、帖称 24GB 显存舒服；本款基座更新（Qwen-Image-2.1）、显存要求更低，但许可非商用。

## 注意

- **非商用**：qwen-research 许可，商用出图不要用这款。
- 成人向内容烘入权重，生成结果注意场合与合规；本页只作选型记录，未下载未实测。
- 下载量为 HF 近 30 天口径，与第 15 名 Civitai 累计口径不可直接横向比。

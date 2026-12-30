# 无审查本地模型精选库

> ⭐ **Support This Project**
>
> [![GitHub stars](https://img.shields.io/github/stars/oeaf/uncensored-local-models?style=social)](https://github.com/oeaf/uncensored-local-models)
> [![GitHub forks](https://img.shields.io/github/forks/oeaf/uncensored-local-models?style=social)](https://github.com/oeaf/uncensored-local-models)
>
> 如果这个项目对你有用，欢迎点个 ⭐ Star！你的支持是我持续更新的动力。

10 个在 Hugging Face 上下载量最高的**无审查（uncensored / abliterated）本地模型**的归类选型手册：一张对比总表、一份按硬件分档的选型指南、每个模型一页评估。名单来自 X 用户 @NFT_Chen 2026-11-08 的帖子《Hugging Face 下载量 TOP10 无审查本地 AI 模型》（[原帖](https://x.com/NFT_Chen/status/2119568276049309961)），排名顺序按帖序，数据由本库逐个复查。

**口径说明（重要）**：本库的下载量是 **HF API 实查的近 30 天下载量（2026-11-14 查）**，与原帖声称的数字口径不同、对不上——个别差距很大（如第 10 名帖称 42.2 万、实查近 30 天只有 18.9 万；第 3 名实查 500 万反而超过帖称）。每个详情页都并列标了「帖称 vs 实查」，不要把帖称数字当真实下载量。

**2026-12-05 追加**：原 TOP10 之外追加 2 款——@NFT_Chen 2026-12-04 帖《Qwen4-35B-A3B 刚开源，拒答率就被锤到 1%》介绍的同一基座两个无审查版（OpenUncensored 与 kitaniai），编号 11、12，不参与原 TOP10 排名；数据实查时点 2026-12-05，口径同本库（HF API 近 30 天）。两款的热度都在各自的 **GGUF 独立仓**里（BF16 仓下载量只有三四位数），总表下载量取 GGUF 仓口径，详情页两仓并列。

**2026-12-09 追加**：再追加 1 款同基座版本——AtomicChat 版，编号 13，不参与原 TOP10 排名；数据实查时点 2026-12-09，口径同本库（HF API 近 30 天）。与 11、12 不同，这款是**单仓**（GGUF 与 bf16/fp8/nvfp4 原版权重同仓），下载量 528 万为同基座三家最高；其最小档 IQ2_XXS 23.1GB 是给自家 App 的闪存流式运行时用的，不改变本库的内存装载硬件结论。

**2026-12-10 追加**：再追加 1 款生图无审查——axiomofmind 的 Moss-image-nsfw-uncensored-lora（基座 OpenMOSS-Team/MOSS-Image-SFT），编号 14，不参与原 TOP10 排名；数据实查时点 2026-12-10，口径同本库（HF API 近 30 天）。与第 7 名 Qwen-Image 的 GGUF 量化整模不同，这款是 74MB LoRA + 约 27GB 已合并全量模型，云端向，16GB 本地机器跑不动完整模型。

**2026-12-10 同日再追加**：第 15 名 PornMaster Krea2（iamddtla，Civitai）——Krea 2 Turbo 的 NSFW 无审查全量微调，生图无审查第三款；数据实查时点 2026-12-10，来源 Civitai API，**下载量为累计口径**（58,233），与本库 HF 近 30 天口径不可直接横向比。量化档位最全（int4 7.87GB 起），但需配 Qwen3-VL-4B 文本编码器与 Qwen Image VAE，帖称 24GB 显存舒服。

**2026-12-12 追加**：再追加 1 款视频生成无审查——ChrisColeTech 的 LTX-2.5-uncensored-v1.1-FP8（基座 Lightricks LTX Video 2.5），编号 16，不参与原 TOP10 排名；本库首款视频模型。来源帖称下载 32.9 万、第三方索引实查 11–13 万量级，口径对不上并列标注；许可证 unknown，满血 FP8 需 24GB 显存级独显，16GB 本地机器跑不动。

**2026-12-14 追加**：再追加 1 款视频 NSFW LoRA——lopi999 的 Wan2.2-I2V_General-NSFW-LoRA（基座 Wan-AI/Wan2.2-I2V-A14B），编号 17，不参与原 TOP10 排名；下载量 525,115（HF API 近 30 天，实查 2026-12-14），MIT，高/低噪双 LoRA 文件配合双专家结构；基座本体量级大，本地需大显存/云端，16GB 跑不动。

**2026-12-14 追加（同日第二批）**：源自 @awefar_ai 按 Mac 统一内存 16G→128G+ 分档清单，补 5 款仓内没有的，编号 18–22：Qwen3.5-9B Abliterated（mradermacher）、Gemma 4 26B-A4B Heretic、Gemma 4 31B Heretic、Qwen3-Coder-Next Heretic、gpt-oss-120b Abliterated；下载量 HF API 实查 2026-12-14。选型指南新增「Mac 统一内存分档」一节。

**2026-12-21 追加**：再追加 1 款——AtomicChat 的 Muse-Glimmer-1.5-30B-Uncensored-GGUF（基座 Meta Muse Glimmer 1.5 30B 多模态），编号 23，不参与原 TOP10 排名；拒答方向消融烘入全部 13 个量化档（Q4_K_M 16.94GB 起步档），下载量 648,849（HF API 近 30 天，实查 2026-12-21，仓建于 2026-12-18）。

**2026-12-25 追加**：再追加 1 款旗舰级大模型——OpenUncensored 的 GLM-5.4-Uncensored（基座 zai-org/GLM-5.4，754B MoE），编号 24，不参与原 TOP10 排名；下载量 283（HF API 近 30 天，实查 2026-12-25，仓建于 2026-12-23）。无 GGUF，MXFP8 全仓约 780GB、作者用 4× B300 服务，本地归「玩不了档」，实际可用路线是作者 API（与官方同价口径）。

**2026-12-25 同日再追加**：再追加 1 款生图无审查——Noctaluna 的 Noct-Q-Uncensored-Qwen-Image-2.1（基座 Qwen/Qwen-Image-2.1），编号 25，不参与原 TOP10 排名；生图无审查第四款，写实摄影向、成人向能力烘入权重不用 LoRA，INT8 单文件 7.3GB、8–12GB 显卡可跑，附 ComfyUI 工作流；下载量 292,470（HF API 近 30 天，实查 2026-12-25），许可 qwen-research **仅限非商业**。

**2026-12-28 追加**：再追加 1 款生图无审查——ModdiAdam 的 Searing_Krea-2_NSFW（基座 Krea-2 Turbo 完整微调），编号 26，不参与原 TOP10 排名；生图无审查第五款，GGUF 两档（Q4_K_M 8.32GB / Q8_0 14.6GB），需配 qwen_image_vae 与 qwen3vl_4b_fp8_scaled 编码器、molbal/ComfyUI-GGUF 加载；来源帖主 8 图实测全过 6/8，称其系列最佳；下载量 6,576（HF API 近 30 天，实查 2026-12-28，仓建于 2026-12-23），许可 krea-2-license。

**2026-12-29 追加**：再追加 1 款同基座精修版——Kujirachan 的 Muse-Glimmer-1.5-30B-CHiPS-Abliterated V2（基座 Meta Muse Glimmer 1.5 30B），编号 27，不参与原 TOP10 排名；只精修 36/731 张量、16 档量化与 Unsloth 原版同体积，作者自测 0 拒答且困惑度偏移由 V1 的 +10.9% 砍到 +2.93%、思考长度回原版 0.991 倍；下载量 14,663（HF API 近 30 天，实查 2026-12-29，仓建于 2026-12-27），Apache-2.0。

**2026-12-30 追加**：再追加 1 款生图无审查——chatrlabs 的 Qwen-Image-2.1-Uncensored-Omni-Quantized（基座 Qwen/Qwen-Image-2.1，Omni v0.2），编号 28，不参与原 TOP10 排名；生图无审查第六款，文生图与局部改图同一权重，13 个量化档（NF4 3.67GB 起、GGUF Q4_K_M 4.47GB 日用档）+ 4/8 步 Turbo LoRA + 6 套 ComfyUI 工作流；下载量 2,014,293（HF API 近 30 天，实查 2026-12-30，本库生图类最高），qwen-research 非商用许可，文本编码器与 VAE 需另下。

**先说清性质**：去审查 / abliterated 模型是社区对开源基座模型的再加工，移除了原厂的安全对齐，输出不受原厂约束。**使用者自担合规与内容责任**；好处是全程本地运行、数据不出机器。下载前请确认你所在地区的法规与模型许可证允许你的用途。

## 对比总表（下载量为 HF API 实查近 30 天，2026-11-14）

| 排名（帖序） | 模型 | 类型 | 参数量 | 近30天下载（实查） | Likes | 许可证 | 量化档位概要 | 一句话点评 | 详情 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Qwen3.8-Flash-Next-GSQ-RCO-abliterated（SC117） | 多模态 | 未标明（分片大仓） | 4,119,079 | 1,001 | Apache-2.0 | 12 个 GGUF，IQ2_XS 起、分片 | 实查下载第二，但低量化也要分片，新手先绕开 | [详情](models/01-qwen3.8-flash-next.md) |
| 2 | Huihui-Qwen3.8-27B-abliterated（huihui-ai） | 多模态 | 27B | 4,094,475 | 2,123 | Apache-2.0 | 55 个 GGUF（含 MTP 变体），档位最全 | Likes 全表第一、更新最勤，27B 级主力之选 | [详情](models/02-qwen3.8-27b.md) |
| 3 | Huihui-Qwen3.6-35B-A3B-abliterated-MTP（huihui-ai） | 多模态（MoE） | 35B-A3B | 5,004,781 | 106 | Apache-2.0 | 13 个 GGUF，Q2_K–Q5_K | 实查下载第一；MoE 推理只激活约 3B，跑得动比看起来轻松 | [详情](models/03-qwen3.6-35b-a3b.md) |
| 4 | Qwen3.5-9B-The-Defiant-Fable-Heretic（DavidAU） | 多模态 | 9B | 2,139,868 | 1,755 | Apache-2.0 | 28 个 GGUF，IQ2_M 起、imatrix | 9B 级人气王，16GB 机器的甜点档 | [详情](models/04-qwen3.5-9b-defiant.md) |
| 5 | Ornith-1.5-9B-uncensored（mradermacher） | 语言 | 9B | 1,704,579 | 280 | Apache-2.0 | 14 个 GGUF | mradermacher 的量化仓，档位齐、口碑稳 | [详情](models/05-ornith-1.5-9b.md) |
| 6 | Gemma-4-E4B-Uncensored-Aggressive（HauhauCS） | 多模态 | E4B（名称标称） | 592,837 | 1,591 | Gemma（非 Apache） | 12 个 GGUF | 小个子高人气，但许可证要单独细看 | [详情](models/06-gemma-4-e4b.md) |
| 7 | Qwen-Image-2.1-Turbo-Uncensored（AtomicChat） | 图像生成 | 未标明 | 634,156 | 817 | Apache-2.0 | 9 个 GGUF，Q2_K–Q5_K | 原 TOP10 里唯一的生图模型，不做对话（同类追加见第 14 名） | [详情](models/07-qwen-image-2.1-turbo.md) |
| 8 | Gemma4-12B-QAT-Uncensored-Balanced（HauhauCS） | 多模态 | 12B | 734,910 | 571 | Gemma（非 Apache） | QAT，仅 Q4_K_M 一档（+mmproj+mtp） | 档位没得选，用 QAT 换同体积下的质量 | [详情](models/08-gemma4-12b-qat.md) |
| 9 | Qwen3-VL-8B-Instruct-abliterated（mradermacher） | 视觉语言（VL） | 8B | 519,241 | 25 | Apache-2.0 | 14 个 GGUF | 专职看图说话，Likes 低但需求对口就值 | [详情](models/09-qwen3-vl-8b.md) |
| 10 | DeepSeek-V4.1-Flash-1017-Uncensored（AtomicChat） | 语言 | 超大（总参未标明） | 189,334 | 650 | MIT | 12 个 GGUF，最低 IQ1_M 就要 4 分片 | 普通机器玩不了，看个热闹 | [详情](models/10-deepseek-v4.1-flash.md) |
| 11（追加） | Qwen4-35B-A3B-Uncensored（OpenUncensored） | 多模态（MoE） | 35B-A3B | 527,668（GGUF 仓，实查 2026-12-05） | 66（GGUF 仓） | Apache-2.0 | GGUF 独立仓 3 档（Q4_K_M 36.0GB 起）+ mmproj + MTP | 传统 Abliteration，帖称拒答率压到 1–2%；档位最全 | [详情](models/11-qwen4-35b-a3b-openuncensored.md) |
| 12（追加） | Qwen4-35B-A3B-Uncensored（kitaniai） | 多模态（MoE） | 35B-A3B | 51,604（GGUF 仓，实查 2026-12-05） | 18（GGUF 仓） | Apache-2.0 | GGUF 独立仓仅 Q4_K_M 一档（36.1GB） | Heretic 2.1.0 手法，明示保多模态 + MTP 不崩；档位没得选 | [详情](models/12-qwen4-35b-a3b-kitaniai.md) |
| 13（追加） | Qwen4-35B-A3B-Uncensored（AtomicChat） | 多模态（MoE） | 35B-A3B | 5,282,855（单仓，实查 2026-12-09） | 1,925 | Apache-2.0 | 单仓 8 档 AD 量化（IQ2_XXS 23.1GB 起）+ mmproj + LoRA，同仓带 bf16/fp8/nvfp4 原版 | 同基座热度第一（下载是第 11 名的 10 倍）；最小档是闪存流式专用、不是内存装载，16GB 仍无望 | [详情](models/13-qwen4-35b-a3b-atomicchat.md) |
| 14（追加） | Moss-image-nsfw-uncensored-lora（axiomofmind） | 图像生成 | 基座 MOSS-Image-SFT | 66,625（实查 2026-12-10） | 1,128 | Apache-2.0 | LoRA 74MB（强度 0.7–0.9）+ 合并完整模型约 27GB | 生图无审查第二款；bf16 全量云端向，16GB 本地跑不动 | [详情](models/14-moss-image-nsfw-lora.md) |
| 15（追加） | PornMaster Krea2（iamddtla） | 图像生成 | 基座 Krea 2 Turbo | 58,233（Civitai 累计，实查 2026-12-10） | 2,735（点赞） | Civitai 页为准 | 全量微调，int4 7.87GB / int8 12.84GB / bf16 25.66GB + Qwen3-VL-4B 编码器 + Qwen Image VAE | 生图无审查第三款，写实向；帖称 24GB 显存舒服，ComfyUI 0.27+ | [详情](models/15-pornmaster-krea2.md) |
| 16（追加） | LTX-2.5-uncensored-v1.1-FP8（ChrisColeTech） | 视频生成 | 基座 LTX Video 2.5 | 帖称 32.9 万 / 第三方索引实查 11–13 万（2026-12-12） | — | unknown | FP8 transformer 约 21.5GB + int8 编码器约 13.2GB + 双 VAE；GGUF Q4–Q8 档 | 本库首款无审查视频模型，五组 LoRA 烘入、4–8 步出片；满血需 24GB 显存，ComfyUI 路线 | [详情](models/16-ltx-2.5-uncensored.md) |
| 17（追加） | Wan2.2-I2V_General-NSFW-LoRA（lopi999） | 视频生成（LoRA） | 基座 Wan2.2-I2V-A14B | 525,115（实查 2026-12-14） | 275 | MIT | 高/低噪双 LoRA 文件，触发词 nsfwsks | 本库第二款无审查视频条目（LoRA 形态）；基座量级大需大显存/云端，16GB 跑不动 | [详情](models/17-wan2.2-i2v-nsfw-lora.md) |
| 18（追加） | Huihui-Qwen3.5-9B-abliterated（mradermacher） | 文本 | 9B | 513,257（实查 2026-12-14） | 148 | Apache-2.0 | Q4 约 5.6GB / Q8 约 9.5GB | 16GB Mac 档中文最稳；与第 4 名同基座不同作者，二选一 | [详情](models/18-qwen3.5-9b-abliterated-mradermacher.md) |
| 19（追加） | Gemma 4 26B-A4B Heretic（llmfan46） | 文本（MoE） | 26B-A4B | 240,368（实查 2026-12-14） | 230 | Apache-2.0 | Q4 约 16.8GB / Q8 约 26.9GB | 32/36GB 甜点档，激活仅 4B 速度快 | [详情](models/19-gemma4-26b-a4b-heretic.md) |
| 20（追加） | Gemma 4 31B Heretic（llmfan46） | 文本 | 31B | 145,782（实查 2026-12-14） | 221 | Apache-2.0 | Q4 约 18.7GB / Q8 约 32.6GB | 偏逻辑长文，32/36GB 档 Q4、48GB 档 Q8 | [详情](models/20-gemma4-31b-heretic.md) |
| 21（追加） | Qwen3-Coder-Next Heretic（llmfan46） | 代码 | — | 702,995（实查 2026-12-14） | 29 | Apache-2.0 | Q4 约 49.8GB | 代码向，96GB 档才丝滑 | [详情](models/21-qwen3-coder-next-heretic.md) |
| 22（追加） | gpt-oss-120b Abliterated（mradermacher） | 文本 | 120B | 157,081（实查 2026-12-14） | 14 | Apache-2.0 | IQ4_XS 约 66.2GB / Q4 约 87.9GB | 128GB+ Mac Studio 档 | [详情](models/22-gpt-oss-120b-abliterated.md) |
| 23（追加） | Muse-Glimmer-1.5-30B-Uncensored（AtomicChat） | 多模态 | 30B | 648,849（实查 2026-12-21） | 525 | Apache-2.0 | 13 档 GGUF，Q4_K_M 16.94GB / IQ2_XXS 7.96GB + LoRA + mmproj 3.85GB | Muse 本地无审查版，消融烘入全档；32GB 档 Q4 起步 | [详情](models/23-muse-glimmer-1.5-30b-uncensored.md) |
| 24（追加） | GLM-5.4-Uncensored（OpenUncensored） | 多模态（MoE） | 754B | 283（实查 2026-12-25，刚发布） | 78 | other（GLM-5.4 License） | 无 GGUF，MXFP8 全仓约 780GB（与原版同格式） | 旗舰去审查，只改 29 个张量、其余与原版逐字节一致；本地玩不了（4× B300），走作者 API | [详情](models/24-glm-5.4-uncensored.md) |
| 25（追加） | Noct-Q-Uncensored-Qwen-Image-2.1（Noctaluna） | 图像生成 | 基座 Qwen-Image-2.1 | 292,470（实查 2026-12-25） | 886 | other（qwen-research，非商用） | INT8 单文件 7.3GB（V4/V3 两版）+ ComfyUI 工作流，需自备 qwen3vl_8b 编码器与 VAE | 生图无审查第四款，写实向、不用 LoRA，8–12GB 显卡可本地跑 | [详情](models/25-noct-q-qwen-image-2.1-uncensored.md) |
| 26（追加） | Searing Krea-2 NSFW（ModdiAdam） | 图像生成 | 基座 Krea-2 Turbo | 6,576（实查 2026-12-28，仓龄 5 天） | 13 | other（krea-2-license） | GGUF 两档 Q4_K_M 8.32GB / Q8_0 14.6GB，需配 qwen_image_vae + qwen3vl_4b_fp8_scaled 编码器，molbal/ComfyUI-GGUF 加载 | 生图无审查第五款，帖主 8 图实测全过 6/8 称系列最佳；Q4 消费级显卡可跑，在线可试 | [详情](models/26-searing-krea-2-nsfw.md) |
| 27（追加） | Muse-Glimmer-1.5-30B-CHiPS-Abliterated V2（Kujirachan） | 多模态 | 30B | 14,663（实查 2026-12-29，仓龄 2 天） | 67 | Apache-2.0 | 16 档 GGUF 与 Unsloth 原版同体积，UD-Q4_K_XL 15.69GB / UD-IQ2_XXS 10.74GB 起 | 同基座去审查精修版，作者自测 0 拒答、困惑度偏移 +2.93%、思考不膨胀 | [详情](models/27-muse-glimmer-1.5-30b-chips-abliterated-v2.md) |
| 28（追加） | Qwen-Image-2.1-Uncensored-Omni-Quantized（chatrlabs） | 图像生成+编辑 | 基座 Qwen-Image-2.1 | 2,014,293（实查 2026-12-30） | 2,604 | other（qwen-research，非商用） | 13 档量化 NF4 3.67GB 起 / GGUF Q4_K_M 4.47GB / BF16 14.23GB + Turbo LoRA，需自备 Qwen3-VL-8B 编码器与 VAE，ComfyUI 0.39.0+ | 生图无审查第六款，文生+改图合一、下载量生图类最高；非商用许可先看 | [详情](models/28-qwen-image-2.1-uncensored-omni-chatrlabs.md) |

## 按硬件选型指南

先说估算口径：GGUF 文件体积 ≈ 参数量 × 每参数字节数（Q4_K 约 0.55–0.6 字节、IQ2_M 约 0.35 字节、Q5_K 约 0.7 字节），运行时还要再留 KV 缓存与系统开销，下面各档的文件体积都是**估算**，下单前以原页文件列表为准。

### 16GB 内存（Mac mini 基础版 / 轻薄本）

- 主力选 **9B 级 Q4_K_M**：第 4 名 Heretic 9B（约 5.6GB）或第 5 名 Ornith 9B，质量和体积平衡最好。
- 第 6 名 Gemma-4-E4B 更小，塞得更轻松，但许可证是 Gemma 不是 Apache。
- 硬要上 27B：第 2 名的 **IQ2_M 档约 10.6GB** 能挤进 16GB，但量化损失明显、速度慢，只适合尝鲜，不适合当主力。
- 第 9 名 Qwen3-VL 8B 的 Q4 档也能跑，适合要看图说话的。

### 32GB 内存 / 24GB 显存

- **27B 的 Q4/Q5 档**是这一档的正菜：第 2 名 Qwen3.8-27B Q4_K_M 约 16.8GB、Q5 约 19–20GB（估算）。
- 追加第 23 名 Muse-Glimmer-1.5-30B 无审查版 Q4_K_M 16.94GB 正好落在这一档（看图另加 mmproj 3.85GB）；16GB 机器只能上 IQ2_XXS 7.96GB 低档尝鲜。同基座追加第 27 名 CHiPS V2 精修版 Q4 档 15.69GB、IQ2_XXS 10.74GB，作者自测副作用更小，16GB 可试 IQ2 档。
- 第 3 名 35B-A3B 的低档（Q2_K/Q3_K，估算约 13–17GB）也能进；它是 MoE，权重全量要装下，但每 token 只激活约 3B，速度比同体积稠密模型快。

### 64GB 内存以上

- 追加的第 11、12 名 Qwen4-35B-A3B 在这一档才进得了门：GGUF 最低档 Q4_K_M 就要 36GB（实查），32GB 档装不下、16GB 无望；帖称的「18GB 能跑」在两个仓里都查无此档。第 13 名（AtomicChat）同理：Q4_K_M 38.6GB 属这一档；其 IQ2_XXS 23.1GB 是闪存流式专用档，不按内存装载口径算。
- 第 3 名 35B-A3B 的高档（Q5_K，估算约 25GB）、第 2 名 27B 的 Q6/Q8 档随便挑。
- 第 1 名 Qwen3.8-Flash-Next 在这一档才有讨论意义：参数量未标明、低量化就已分片，先看原页文件总大小再决定。

### 玩不了档

- 追加第 24 名 **GLM-5.4-Uncensored**：754B、MXFP8 约 780GB，作者用 4× B300 + vLLM 服务，家用机器完全没戏；真要用走 OpenUncensored API（$1.40/$4.40 每百万 token 口径）或租大显存云机。
- 第 10 名 **DeepSeek-V4.1-Flash**：最低的 IQ1_M（约 1.5 bit 极端量化）就已经是 4 个分片，总参数量未标明但体量摆在那里。普通家用机器要么装不下、要么慢到不可用，别惦记；真想玩 DeepSeek 系，本地小模型另找蒸馏版。

### 按需求补一句

- **要生图**：六款——追加第 28 名 Qwen-Image-2.1-Uncensored-Omni（chatrlabs，文生+改图合一、下载量生图类最高，GGUF Q4_K_M 4.47GB 日用档+Turbo LoRA 8 步，但 qwen-research 非商用、编码器与 VAE 另下）；追加第 26 名 Searing Krea-2 NSFW（Krea-2 Turbo 完整微调 GGUF 两档，Q4 8.32GB 消费级显卡可跑，帖主实测全过 6/8；需 molbal/ComfyUI-GGUF）；追加第 25 名 Noct-Q（Qwen-Image-2.1 无审查写实版，INT8 7.3GB、8–12GB 显卡本地可跑、不用 LoRA，但非商用许可）；第 7 名 Qwen-Image 2.1 Turbo（GGUF 量化整模，可从低档试本地）、追加第 14 名 Moss-image NSFW LoRA（LoRA + 约 27GB 合并全量，云端向）、追加第 15 名 PornMaster Krea2（全量微调，量化档位最全，写实向，帖称 24GB 显存舒服）。都是 text-to-image，不做对话，别下错。
- **要视频**：追加第 17 名 Wan2.2-I2V NSFW LoRA（图生视频、下载量 52.5 万为视频类最高，需 Wan2.2-A14B 基座+大显存/云端）；追加第 16 名 LTX-2.5 无审查版（文生/图生/音生视频，ComfyUI + 新版 GGUF loader；满血 FP8 需 24GB 显存级独显，GGUF 低档 12–16GB 显存降分辨率可试；许可证 unknown）。

### Mac 统一内存分档（2026-12-14，源自 @awefar_ai 清单，体积为帖内口径）

- **16GB**（默认显存上限约 10.7GB）：第 6 名 Gemma 4 E4B Heretic（Q4 5.3/Q8 8.0GB）、第 18 名 Qwen3.5-9B Abliterated（Q4 5.6/Q8 9.5GB，中文最稳）、第 4 名 Heretic 9B
- **32/36GB 甜点档**：第 2 名 Qwen3.8-27B（Q4 16.6GB）、第 19 名 Gemma 4 26B-A4B（Q4 16.8GB，MoE 快）、第 20 名 Gemma 4 31B（Q4 18.7GB，逻辑长文）
- **48GB**（显存上限约 36GB）：上一档三款全部拉满 Q8（29.1/26.9/32.6GB）；尝鲜第 13 名 Qwen4-35B-A3B 用 AD-IQ3_S 双分片约 31.1GB
- **64GB**（显存上限约 48GB）：第 13 名 AD-Q4_K_M 双分片 38.6GB（两分片同目录）
- **96GB 真甜点旗舰**（显存上限约 72GB）：第 13 名切 Q8_0 约 60GB 还留长上下文；第 21 名 Qwen3-Coder-Next（Q4 49.8GB）；Flash-Next Q2_0 约 66.8GB
- **128GB+ Mac Studio**（显存上限 96GB+）：Flash-Next v2 高档、第 22 名 gpt-oss-120b、第 10 名 DeepSeek-V4.1-Flash（SSD 卸载，需 HF 同意协议）
- 跑 Qwen4 / Flash-Next 记得 llama.cpp / LM Studio 更到最新版
- **要看图说话（VL）**：第 9 名 Qwen3-VL 8B 是专职款；第 2/3/4/6/8 名本身也都是多模态，聊天带图一并能处理。

## 怎么跑

这 10 个全是 GGUF 格式，通用跑法就三条，无需逐个装环境（追加的第 11、12 名 GGUF 在各自独立仓，一样适用；它们的 BF16 仓是 safetensors，走 vLLM / SGLang 那条线，不在本节范围）：

- [Ollama](https://ollama.com)：命令行一行拉起，适合长期挂着当本地 API。
- [LM Studio](https://lmstudio.ai)：图形界面，搜模型、下量化档、点运行，适合新手和对比试档。
- [llama.cpp](https://github.com/ggml-org/llama.cpp)：最底层的官方实现，参数最全，适合折腾党。

多模态款注意要连同 mmproj 文件一起下（LM Studio 会自动提示，Ollama/llama.cpp 需手动对应）；MoE 款（第 3 名）记得选带 MTP 的文件时用支持的运行时版本。

## 每个模型一页

- [01 · Qwen3.8-Flash-Next（SC117）](models/01-qwen3.8-flash-next.md) —— 实查下载第二的分片大仓
- [02 · Huihui-Qwen3.8-27B](models/02-qwen3.8-27b.md) —— Likes 第一的 27B 主力
- [03 · Huihui-Qwen3.6-35B-A3B](models/03-qwen3.6-35b-a3b.md) —— 实查下载第一的 MoE
- [04 · Qwen3.5-9B-Defiant-Heretic（DavidAU）](models/04-qwen3.5-9b-defiant.md) —— 9B 级人气王
- [05 · Ornith-1.5-9B（mradermacher）](models/05-ornith-1.5-9b.md) —— 稳妥的 9B 量化仓
- [06 · Gemma-4-E4B-Aggressive（HauhauCS）](models/06-gemma-4-e4b.md) —— 小个子高人气
- [07 · Qwen-Image-2.1-Turbo（AtomicChat）](models/07-qwen-image-2.1-turbo.md) —— 唯一的生图款
- [08 · Gemma4-12B-QAT-Balanced（HauhauCS）](models/08-gemma4-12b-qat.md) —— QAT 只有一档
- [09 · Qwen3-VL-8B（mradermacher）](models/09-qwen3-vl-8b.md) —— 专职视觉语言
- [10 · DeepSeek-V4.1-Flash（AtomicChat）](models/10-deepseek-v4.1-flash.md) —— 普通机器玩不了
- [11 · Qwen4-35B-A3B-Uncensored（OpenUncensored）](models/11-qwen4-35b-a3b-openuncensored.md) —— 追加：档位最全、GGUF 下载 52.8 万
- [12 · Qwen4-35B-A3B-Uncensored（kitaniai）](models/12-qwen4-35b-a3b-kitaniai.md) —— 追加：Heretic 2.1.0 手法，GGUF 只有一档
- [13 · Qwen4-35B-A3B-Uncensored（AtomicChat）](models/13-qwen4-35b-a3b-atomicchat.md) —— 追加：同基座热度第一（下载 528 万），最小档为 iPhone 闪存流式路线
- [14 · Moss-image-nsfw-uncensored-lora（axiomofmind）](models/14-moss-image-nsfw-lora.md) —— 追加：生图无审查第二款，LoRA + 合并全量，云端向
- [15 · PornMaster Krea2（iamddtla）](models/15-pornmaster-krea2.md) —— 追加：生图无审查第三款，Krea 2 全量微调，写实向（Civitai）
- [16 · LTX-2.5-uncensored-v1.1-FP8（ChrisColeTech）](models/16-ltx-2.5-uncensored.md) —— 追加：首款无审查视频模型，ComfyUI 路线，满血需 24GB 显存
- [17 · Wan2.2-I2V_General-NSFW-LoRA（lopi999）](models/17-wan2.2-i2v-nsfw-lora.md) —— 追加：视频 NSFW LoRA，下载量视频类最高，需大显存/云端
- [18 · Huihui-Qwen3.5-9B-abliterated（mradermacher）](models/18-qwen3.5-9b-abliterated-mradermacher.md) —— 追加：16GB 档中文最稳
- [19 · Gemma 4 26B-A4B Heretic（llmfan46）](models/19-gemma4-26b-a4b-heretic.md) —— 追加：MoE 速度快
- [20 · Gemma 4 31B Heretic（llmfan46）](models/20-gemma4-31b-heretic.md) —— 追加：逻辑长文
- [21 · Qwen3-Coder-Next Heretic（llmfan46）](models/21-qwen3-coder-next-heretic.md) —— 追加：代码向
- [22 · gpt-oss-120b Abliterated（mradermacher）](models/22-gpt-oss-120b-abliterated.md) —— 追加：128GB+ 档
- [23 · Muse-Glimmer-1.5-30B-Uncensored（AtomicChat）](models/23-muse-glimmer-1.5-30b-uncensored.md) —— 追加：Muse 本地无审查版，32GB 档 Q4 起步
- [24 · GLM-5.4-Uncensored（OpenUncensored）](models/24-glm-5.4-uncensored.md) —— 追加：754B 旗舰去审查，本地玩不了、走 API
- [25 · Noct-Q-Uncensored-Qwen-Image-2.1（Noctaluna）](models/25-noct-q-qwen-image-2.1-uncensored.md) —— 追加：生图无审查第四款，写实向 INT8 7.3GB，非商用
- [26 · Searing Krea-2 NSFW（ModdiAdam）](models/26-searing-krea-2-nsfw.md) —— 追加：生图无审查第五款，Krea-2 Turbo 完整微调 GGUF 两档，Q4 8.32GB
- [27 · Muse-Glimmer-1.5-30B-CHiPS-Abliterated V2（Kujirachan）](models/27-muse-glimmer-1.5-30b-chips-abliterated-v2.md) —— 追加：同基座去审查精修版，0 拒答且思考不膨胀
- [28 · Qwen-Image-2.1-Uncensored-Omni-Quantized（chatrlabs）](models/28-qwen-image-2.1-uncensored-omni-chatrlabs.md) —— 追加：生图无审查第六款，文生+改图合一，下载量生图类最高，非商用

## 备注

- 本库第 2 名 huihui 的 Qwen3.8-27B 与 awesome-skills 里原单条收录的「Qwen3.8-27B-Uncensored」（JonathanColetti 版 GGUF）是**同一基座（Qwen3.8-27B 去审查）的不同量化仓**，不是同一个仓库；awesome-skills 那条单条现已并入本库，不要重复计数。
- 数据时点：原 TOP10 为 2026-11-14，追加的第 11、12 名为 2026-12-05，第 13 名为 2026-12-09，第 14、15 名为 2026-12-10（第 15 名数据来源 Civitai API，下载量为累计口径），第 16 名为 2026-12-12（下载量帖称与第三方索引实查口径对不上），第 17–22 名为 2026-12-14，第 23 名为 2026-12-21，第 24、25 名为 2026-12-25，第 26 名为 2026-12-28，第 27 名为 2026-12-29，第 28 名为 2026-12-30。下载量、Likes、文件数都会变，选型时以 HF 原页当前状态为准。
- 「abliterated / heretic」指用消融等手段移除基座模型的拒答倾向，不等于模型能力变强；同名不同作者的再加工质量参差，认准上表链接里的作者仓。

## License

本库的整理文字为 MIT；各模型自身的许可证见对比总表与各自详情页，以 HF 原页为准。

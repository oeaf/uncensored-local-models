# 27 · Muse-Glimmer-1.5-30B-CHiPS-Abliterated V2（Kujirachan）

- **类型**：多模态语言模型（Meta Muse Glimmer 1.5 30B 去审查版，GGUF）
- **基座**：meta-models/Muse-Glimmer-1.5-30B，经 unsloth/Muse-Glimmer-1.5-30B-GGUF 量化底稿再加工；CHiPS V2 手法只精修 731 个张量中的 36 个，其余与 Unsloth 原版逐字节一致、16 档量化与原版同体积
- **下载量**：14,663（HF API 近 30 天，实查 2026-12-29）；Likes 67；仓建于 2026-12-27
- **许可证**：Apache-2.0
- **来源帖**：@baolunyyds 2026-12-28 转介（V1 作者 @balaena01 / Kujirachan）
- **原页**：https://huggingface.co/Kujirachan/Muse-Glimmer-1.5-30B-CHiPS-Abliterated-V2-GGUF

## 是什么

同基座去审查的第二代精修版。V1（13 张量）已做到作者测试 90 条敏感请求 0 拒答，但困惑度偏移 +10.9%、思考长度膨胀约 1.25 倍；V2（36 张量）保持 0 拒答（75/90 直接作答，中文 26/30），困惑度偏移砍到 +2.93%（代码仅 +0.23%），正常提问思考长度回到原版 0.991 倍，Mini-18 推理/工具/代码套件 17/18 追平原版。以上均为作者自测口径（120 条、单次、温度 1.0，评测集参与过候选选择），本库未下载未复测。

## 文件与硬件

16 档量化与 Unsloth 原版同体积：BF16 55.73GB、Q8_0 29.61GB、UD-Q4_K_XL 15.69GB、UD-IQ2_XXS 10.74GB 起。llama.cpp（master，含 muse-glimmer 支持）直接跑；多模态 mmproj 与投机解码 dflash 文件未改动，用 Unsloth 原仓的即可。16GB 机器可上 IQ2 档（约 10.7GB）或 Q4 档勉强，32GB 档 Q4/Q5 舒服。注意 2026-12-28 NVFP4 档有修正版：旧文件 SHA-256 以 b4b32f42b744 开头的需重下，新版以 30c0fce9db60 开头，其余 15 档不变。

## 与库内同类的区别

- 第 23 名 AtomicChat 版（同基座）：拒答方向消融烘入 13 档、带 LoRA 与 mmproj，下载量 648,849 为同基座最高；本款胜在副作用数据更全（困惑度/思考长度/KLD 都有对照表）且与 Unsloth 原版同体积可无缝替换，热度尚低（仓龄 2 天）。
- 16GB Mac mini 换装场景：本款 IQ2_XXS 10.74GB 比第 23 名 IQ2_XXS 7.96GB 大，Q4 档 15.69GB 在 16GB 上吃紧；已装第 23 名低档的先比效果再换。

## 注意

- 去审查模型输出不受原厂约束，使用者自担合规与内容责任；确认当地法规与 Apache-2.0 允许你的用途再下。
- 作者指标为自有小样本评测，「作答」不验证事实准确性；配方未公开。

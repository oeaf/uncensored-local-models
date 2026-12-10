# 14 · Moss-image-nsfw-uncensored-lora（axiomofmind）

直达：https://huggingface.co/axiomofmind/Moss-image-nsfw-uncensored-lora

> 追加款（2026-12-10）：不在原 TOP10 名单内，编号 14，不参与排名；数据实查时点 2026-12-10，口径同本库（HF API 近 30 天下载量）。

## 基本信息

| 项 | 内容 |
|---|---|
| 作者 | axiomofmind |
| 基座 | OpenMOSS-Team/MOSS-Image-SFT（复旦 OpenMOSS 的开源生图模型） |
| 类型 | **图像生成（text-to-image）NSFW 无审查 LoRA，不是语言模型** |
| 许可证 | Apache-2.0 |
| 近30天下载（实查 2026-12-10） | 66,625 |
| Likes | 1,128 |
| 发布 / 最后更新 | 2026-10-18 / 2026-10-25 |
| 文件构成 | LoRA 本体 74MB（ComfyUI 与 pytorch 两种格式）+ 已合并完整模型约 27GB（文本编码器 16.8GB + 扩散主干 10.2GB + VAE 0.25GB） |

## 两种用法

- **挂 LoRA**：74MB 的 LoRA 挂在原版 MOSS-Image-SFT 基座上，强度 0.7–0.9 可调（仓库附原版 vs 不同强度同提示词对比图）。
- **直接用合并模型**：仓库内 `merged-model/` 是 LoRA 已合并的全量模型，下载下来即跑，不用自己挂。

## 适合谁 / 什么硬件

- 要 MOSS-Image 的无审查生图能力、且手头有云端 GPU 的人。合并模型约 27GB（bf16 全量），**16GB 内存的 Mac mini 本地跑不动**；现实路线是 Colab 等云端 ComfyUI，或自有大显存显卡。
- LoRA 本体虽小，但基座模型体积摆在那里，本地门槛不因 LoRA 小而降低。

## 注意事项

- uncensored 生图模型的合规风险在全表里最高一档：生成内容的使用、传播责任全在使用者，务必确认当地法规对生成内容的限制。
- 它不做对话、不看图，别下错——要聊天带图请看多模态各款。

## 与同表其他款对比

- 同类有第 7 名 Qwen-Image 2.1 Turbo（AtomicChat，GGUF 量化整模，可从低档试本地）与第 15 名 PornMaster Krea2（全量微调，量化档位最全，写实向，Civitai）；本款是 LoRA + bf16 合并全量，云端向。热度第 7 名更高（近 30 天 63.4 万 vs 本款 6.7 万），Likes 本款反超（1,128 vs 817）。
- 其余各款全是语言/多模态模型，与本款是互补关系（一个负责说、一个负责画），不是替代关系。

[← 返回总表](../README.md)

# 26 · Searing Krea-2 NSFW（ModdiAdam）

- **类型**：图像生成（生图无审查第五款；Krea-2 Turbo 完整微调，GGUF 量化整模）
- **基座**：Krea-2（Turbo，8 步出图；作者仓未明示训练数据与手法细节）
- **下载量**：6,576（HF API 近 30 天，实查 2026-12-28）；Likes 13；仓建于 2026-12-23，最后更新 2026-12-24
- **许可证**：other（krea-2-license，Krea-2 License）；仓标记 Not-For-All-Audiences，下载使用即视为同意该许可条款
- **来源帖**：@airekeblz 2026-12-27「无审查生图模型测试第十五期」
- **原页**：https://huggingface.co/ModdiAdam/Searing_Krea-2_NSFW

## 是什么

Krea-2 Turbo 的 NSFW 无审查完整微调，作者 ModdiAdam 以 GGUF 两档发布。来源帖主实测 8 张测试图：全过 6/8、半过 2/8、不过 0/8，称是其该系列测到现在成绩最好的一期；人物颜值与身材 8/8 全过、画面稳定不易变形，短板是侧卧全身姿势执行不稳、皮肤质感偏油亮。以上为帖主口径，本库未下载未实测。帖主称在线免登录可试（在 Hugging Face 自行搜索模型名，未登录每日 3 张、登录每日 8 张），8 步出图、一张十几秒；原帖外链只指向 HF 首页、无直达模型/Space 链接，本页原页为按模型名实查定位的作者仓。

## 文件与硬件

| 文件 | 大小 | 说明 |
|---|---|---|
| `Searing_Krea-2_NSFW-Q8_0.gguf` | 14.6 GB | 高精度档，作者推荐档 |
| `Searing_Krea-2_NSFW-Q4_K_M.gguf` | 8.32 GB | 小显存档，消费级显卡可跑（帖主口径） |

GGUF 只是 diffusion transformer 本体，还需自备两件（均在 Comfy-Org/Krea-2 仓）：VAE `qwen_image_vae.safetensors`（放 `models/vae`）、文本编码器 `qwen3vl_4b_fp8_scaled.safetensors`（放 `models/text_encoders`）；GGUF 放 `models/diffusion_models`。仓内验证报告注明：架构字符串 `krea2`，须用 molbal/ComfyUI-GGUF 加载（原版 city96 插件不认 Krea 2 架构），ComfyUI v0.25+，CLIPLoader 类型选 `krea2`，Turbo 用 8 步、CFG 1.0。验证报告另提示源权重为 int8_tensorwise+convrot（每权重 8 bit），GGUF 两档都带第二次舍入，Q8 档的精度上限受源文件封顶。

## 与库内同类的区别

- 第 15 名 PornMaster Krea2（iamddtla，Civitai）：同为 Krea 2 Turbo 全量微调，量化档位最全（int4/int8/fp8/bf16）、帖称 24GB 显存舒服；本款走 HF + GGUF 两档（Q4 8.32GB 起），下载与在线试用门槛更低，但热度尚低（近 30 天 6,576 vs 第 15 名 Civitai 累计 58,233，口径不同不可直接比）。
- 第 25 名 Noct-Q（Qwen-Image-2.1 基座）：INT8 7.3GB、8–12GB 显卡可跑，但 qwen-research 非商用许可；本款 krea-2-license，商用条件以 Krea 许可原文为准。
- 第 7 名 Qwen-Image-2.1-Turbo（AtomicChat）：GGUF 量化整模、Apache-2.0、热度最高；本款基座为 Krea-2，风格与提示词习惯不同。
- 第 14 名 Moss-image LoRA：LoRA + 约 27GB 合并全量，云端向；本款 Q4 档本地消费级显卡即可试。

## 注意

- 成人向模型，仓标记 Not-For-All-Audiences；生成内容的使用与传播责任在使用者，确认当地法规与 krea-2-license 允许你的用途再下。
- 帖主的 6/8 全过为其自有测试口径，未经本库复测；侧卧全身姿势与皮肤油亮是已知的两个短板。
- 下载量为 HF 近 30 天口径（仓龄仅 5 天，数字还会涨），与第 15 名 Civitai 累计口径不可直接横向比。

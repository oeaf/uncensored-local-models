# 13 · Qwen4-35B-A3B-Uncensored（AtomicChat）

直达（单仓，GGUF 与原版权重同仓）：https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF

## 基本信息

| 项 | 内容 |
|---|---|
| 作者 | AtomicChat |
| 基座 | Qwen4-35B-A3B（阿里 2026-12-04 开源） |
| 类型 | 多模态（MoE） |
| 参数量 | 35B 总参 / 每 token 激活约 3B（A3B） |
| 许可证 | Apache-2.0 |
| 近30天下载（实查 2026-12-09） | **5,282,855**（单仓口径） |
| Likes | 1,925 |
| 最后更新 | 2026-12-08 |
| GGUF | 根目录 8 档 AD 量化（IQ2_XXS / IQ2_XS / IQ3_S / IQ4_XS / Q4_K_M / Q5_K_M / Q6_K / Q8_0，均两分片）+ LoRA（0.11GB）+ mmproj（BF16 / F16 各 0.90GB）；同仓另有 bf16 / fp8 / nvfp4 三套原版 safetensors 权重（子目录）与 ple-shards 分片方案文件 |

## 来源 vs 实查

来源：@Lovislexus 2026-12-07 的 iPhone 部署帖（用 AtomicChat 自家 App 在 iPhone 上闪存流式跑这款）；本页数据为 2026-12-09 经 HF API 复查。

| 口径 | 内容 |
|---|---|
| 帖路语境 | 这款是 AtomicChat App 生态的当家模型：最小档 IQ2_XXS 是给**闪存流式运行时**准备的——权重躺在手机闪存里 mmap 边读边算，不是整包载入内存 |
| 实查（各档完整体积，两分片合计） | IQ2_XXS **23.1GB**、IQ2_XS 24.2GB、IQ3_S 31.1GB、IQ4_XS 35.4GB、Q4_K_M 38.6GB、Q5_K_M 43.7GB、Q6_K 54.1GB、Q8_0 60.0GB |
| 注意口径差别 | 「23.1GB 能在手机上跑」成立的前提是它家 App 的流式运行时；换成 llama.cpp 等常规内存装载口径，23.1GB 权重在 16GB 机器上照样装不下。仓内 `recompute-20261205/` 附 MMLU / KL 等重算指标，属作者自测口径，本库未复核 |

## 适合谁 / 什么硬件

MoE 的关键：**权重 35B 全量都要有地方放，但每 token 只激活约 3B**，速度接近小模型、体积按大模型算。

- **iPhone / 手机路线**：走 AtomicChat App + IQ2_XXS（23.1GB），靠闪存流式；需要大容量机型与约 24GB 空闲存储，速度以 App 实测为准。
- **Mac / PC 内存装载**：16GB 档无望（最小档 23.1GB 已超内存）；IQ3_S 31.1GB 名义贴近 32GB 档，但加 mmproj、KV 缓存与系统占用后没有余量，**48GB 档起步才稳**；Q4_K_M 38.6GB 是 **64GB 档**的正经选择。
- bf16 / fp8 / nvfp4 子目录是给服务器推理框架与 NVIDIA 新卡的，不是本地玩家的入口。

## 注意事项

- 单仓多内容：GGUF 在根目录、原版权重在子目录，整仓全量拉取约 600GB——务必按需只下目标档位的两个分片（缺一不可）。
- AD 前缀是这家自有的量化线；`lock_nonple.py` 与 `ple-shards/` 是其分片方案的配套文件，常规 GGUF 用法用不到。
- 「去审查」= 输出不受原厂对齐约束，使用自担合规责任。

## 与同表其他款对比

- 和第 11 名 OpenUncensored 版：同基座。这款下载量是那款的 10 倍、档位同样齐全，还多了手机闪存路线与重算指标；那款胜在仓结构简单（GGUF 独立仓、含 MTP）。
- 和第 12 名 kitaniai 版：那款主打 Heretic 2.1.0 手法与多模态保全、只有一档；这款是发行量与生态（自家 App）取胜，手法细节以作者自述为准。

[← 返回总表](../README.md)

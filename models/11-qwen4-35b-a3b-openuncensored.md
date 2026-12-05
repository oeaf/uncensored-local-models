# 11 · Qwen4-35B-A3B-Uncensored（OpenUncensored）

直达（BF16 仓）：https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored
直达（GGUF 仓）：https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored-GGUF

## 基本信息

| 项 | 内容 |
|---|---|
| 作者 | OpenUncensored |
| 基座 | Qwen4-35B-A3B（阿里 2026-12-04 开源） |
| 类型 | 多模态（MoE） |
| 参数量 | 35B 总参 / 每 token 激活约 3B（A3B） |
| 许可证 | Apache-2.0 |
| 近30天下载（实查 2026-12-05） | BF16 仓 **1,734**；GGUF 仓 **527,668**（热度全在 GGUF 仓） |
| Likes | BF16 仓 218；GGUF 仓 66 |
| 最后更新 | 2026-12-04 |
| GGUF | 独立仓 3 档：Q4_K_M 36.0GB / Q6_K 51.0GB / Q8_0 59.4GB，另有 mmproj 0.9GB 与 MTP 文件（Q4_K_M 版 MTP 1.3GB） |

## 帖称 vs 实查

来源：@NFT_Chen 2026-12-04 帖《Qwen4-35B-A3B 刚开源，拒答率就被锤到 1%》。

| 口径 | 内容 |
|---|---|
| 帖称（作者自述） | 传统 Abliteration 权重编辑：拒答率 97% → 2%（思考 OFF）、99% → 1%（思考 ON）；MMLU 70.0% → 71.3% |
| 实查 | 拒答率与 MMLU 均为作者自测口径，本库未复核；下载量以 HF API 为准（见上表） |
| 帖称硬件 | 同帖引用的量化帖称「3-bit 约 18GB 就能本地跑」 |
| 实查硬件 | 本仓与 kitaniai 仓的 GGUF 最低只有 Q4_K_M **36GB**，18GB 档不存在——别按帖称估机器 |

## 适合谁 / 什么硬件

MoE 的关键：**权重 35B 全量都要装进内存/显存，但每 token 只激活约 3B**，速度接近小模型、体积按大模型算。体积为原页实查：

- Q4_K_M 36.0GB（再加 MTP 1.3GB、mmproj 0.9GB，全套约 38.2GB）：**64GB 内存档**才从容；32GB 档装不下。
- Q6_K 51.0GB / Q8_0 59.4GB：64GB 档紧、96GB+ 档稳。
- 16GB 机器：无望，别惦记。

## 注意事项

- GGUF 在**独立仓**，BF16 仓是 33 个 safetensors 分片、共 113.7GB，下错仓白费流量。
- 文件名带 MTP（多 token 预测）与 mmproj（多模态投影），用支持的运行时版本、且多模态要连 mmproj 一起下。
- 「abliterated」= 去拒答消融，输出不受原厂对齐约束，使用自担合规责任。

## 与同表其他款对比

- 和第 3 名 Huihui-Qwen3.6-35B-A3B（上一代同规格 MoE）：第 3 名 Q4 档约 21GB 能进 32GB 档，这款 Q4_K_M 36GB 起步、门槛高一档；胜在基座更新（Qwen4，原生 1M 上下文）。
- 和第 12 名 kitaniai 版：同基座、两种去审查手法。这一款档位全（3 档 + MTP + mmproj）、GGUF 下载量高一个量级（52.8 万 vs 5.2 万）；kitaniai 版卖点是 Heretic 手法保多模态与 MTP 不崩。

[← 返回总表](../README.md)

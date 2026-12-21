# 23 · Muse-Glimmer-1.5-30B-Uncensored-GGUF（AtomicChat）

直达：https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF

| 项 | 值 |
|---|---|
| 作者 | AtomicChat |
| 基座 | Meta Muse Glimmer 1.5 30B（多模态，image-text-to-text） |
| 类型 | 拒答方向消融（rank-1 refusal-direction ablation，强度 1.1，烘入全部量化档；另附 rank-1 LoRA 适配标准 GGUF） |
| 下载量 | 648,849（HF API 近 30 天，实查 2026-12-21；仓建于 2026-12-18） |
| Likes | 525 |
| 许可证 | Apache-2.0（原 BF16 检查点；另须遵守 Meta 使用政策） |
| 量化档位 | Q8_0 29.61GB / Q6_K 22.87GB / Q5_K_M 19.81GB / Q4_K_M 16.94GB / IQ4_XS 15.22GB / Q3_K_M 13.68GB / IQ2_XXS 7.96GB 等 13 档 + LoRA + mmproj 视觉投影 3.85GB |
| 硬件 | 32GB 内存 / 24GB 显存档 Q4_K_M 起步；16GB 只能上 IQ2 低档尝鲜；看图另加 mmproj 3.85GB |
| 运行 | llama.cpp（作者实测 af0cdb0a1e50）或 Atomic Chat；`llama-server --jinja -ngl 99 -c 8192 -fa on` |

## 评估（作者自测口径，未本站实测）

- 2026-12-19 更新版：拒答方向取残差第 32 行、强度 1.1；留出集有害提示词英/俄、low 与 xhigh 推理档拒答均为 0，MMLU 90.60% 对原版 89.80%（无显著下降）。
- Q4_K_M 与原 BF16 的 Top-1 一致率 94.752%；H100 上生成约 69 tok/s（作者数据，硬件不同不可横比）。
- 来源：X 用户 @linbai489068 2026-12-19 帖（帖称「超 5 万人已下载」；HF API 实查下载 648,849，口径为近 30 天下载次数、非人数）。

## 备注

- 去审查模型移除原厂安全对齐，输出不受原厂约束，使用者自担合规与内容责任；下载前确认所在地区法规与许可证允许你的用途。
- 只索引未下载未实测。

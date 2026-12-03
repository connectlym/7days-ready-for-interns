# 7-Day AI Model Crash Course

从 RNN 到 LLM 的七天复习手册，中 / 英 / 日三语版本。面向找实习前的短期冲刺，理论 → 代码 → 自测三层结构，纯静态单文件、零外部依赖、完全离线可用。

Seven-day crash course from RNN to LLM, available in Chinese, English and Japanese. Fully offline single-file HTML, no external dependencies.

## 文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 语言选择入口页 |
| `7days-ready-for-interns_zh.html` | 中文版 |
| `7days-ready-for-interns_en.html` | English |
| `7days-ready-for-interns_ja.html` | 日本語 |

## 七天内容

1. **Day 1** — RNN → LSTM / GRU → Seq2Seq → Attention（手写 RNN Cell）
2. **Day 2** — Transformer 拆解：缩放点积注意力、多头、RoPE、Pre-LN（手写 MHA + RoPE；Encoder / Decoder 概念辨析）
3. **Day 3** — LLM 架构与训练范式：CLM / MLM、Scaling Law、MoE 与激活参数命名
4. **Day 4** — 推理与 KV Cache：prefill / decode、显存账、PagedAttention、投机解码、量化
5. **Day 5** — 奖励模型与 RLHF：RM 损失、PPO、DPO、reward hacking
6. **Day 6** — 算力与分布式：6ND、显存构成、DP / TP / PP / ZeRO、访存瓶颈
7. **Day 7** — RAG / Agent / 评测 + 面试冲刺

## 使用方式

- **本地**：下载仓库，双击任意 HTML 文件即可。不需要服务器、不需要联网。
- **GitHub Pages**：仓库根目录已包含 `index.html`，在仓库 Settings → Pages 中把 Source 设为 `main` / `root`，即可直接把入口页作为站点首页发布。
- **打印**：`Ctrl / Cmd + P` 导出 PDF，打印样式会隐藏工具条和导航、保留笔记正文。

## 笔记与隐私

- 每天底部的笔记框自动保存到**当前浏览器的 localStorage**，任何内容都不会上传或发送到外部服务。
- 三语版使用不同的存储键前缀：中文版 `ai7d_`、英文版 `ai7d_en_`、日文版 `ai7d_jp_`，进度与笔记互不干扰。
- 顶部工具条提供「复制全部笔记」「下载为 .md」「清空」。换浏览器、无痕模式或清理缓存会导致本地笔记丢失，请自行下载备份。

## 技术说明

- 无 CDN、无框架、无构建步骤；公式使用 Unicode + HTML 上下标排版，Python 语法高亮为内联轻量实现。
- 三个版本内容独立维护，结构保持一致；点击页头的语言标签可互相跳转。

## License

MIT — 见 [LICENSE](LICENSE)。

---

*If you find a factual error or a broken link, please open an issue or PR.*

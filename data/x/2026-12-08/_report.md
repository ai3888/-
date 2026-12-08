# X 上的 AI 前沿 · 2026-12-08

**一句话**：阿里用 HappyWan 把「多参考 + 长视频」推到 45 秒，Cohere 换了开放 ASR 的 SOTA；研究侧最值得看的是 Epoch 给「模型会不会从练习中学」造出了可度量基准。

## 值得看（12 条）

| 分 | 内容 | 链接 |
|---|---|---|
| 5 | HappyWan：45 秒长视频 + 70 个全模态参考，两图零提示词出片 | [testingcatalog](https://x.com/testingcatalog/status/2129994457323872469) |
| 4 | Cohere Transcribe 2.0：开放 ASR 新 SOTA，Apache 2.0 | [simonw](https://x.com/simonw/status/2130056958887780487) |
| 4 | NVIDIA tmol：Rosetta 重做成 GPU 版，蛋白质验证提速 362 倍 | [NVIDIAHealth](https://x.com/NVIDIAHealth/status/2130067374363849006) |
| 4 | AI2 的 Vernier：天气降尺度到 100 米，开放权重 | [allen_ai](https://x.com/allen_ai/status/2129988802512830736) |
| 4 | EBR-bench：模型练 8 局后拿到人类练习收益的 80% | [EpochAIResearch](https://x.com/EpochAIResearch/status/2130058155665334578) |
| 4 | DeepMind：agent 集群能否稳定胜过单个最强 agent | [omarsar0](https://x.com/omarsar0/status/2129958618309222756) |
| 4 | FrontierScience：会做实验不算本事，会设计实验才省算力 | [omarsar0](https://x.com/omarsar0/status/2129949636425052436) |
| 4 | Nano Banana 3 基本确认：4K、透明 PNG，即将上线 | [testingcatalog](https://x.com/testingcatalog/status/2130094977489526946) |
| 4 | Quark 1M：1.65 亿参数带 100 万上下文，Apache 2.0 | [EmperoAI](https://x.com/EmperoAI/status/2130082812791341504) |
| 3 | Qwen4-35B 的 MTP 嫁接：快 15–20% 且不用重下 GGUF | [danielhanchen](https://x.com/danielhanchen/status/2129947240072724692) |
| 3 | BLIP-3D：文本/图像到 3D 的完整配方与数据全开放 | [_akhaliq](https://x.com/_akhaliq/status/2130220256451084794) |
| 3 | 加州两项「给前沿模型控速」法案 | [NeelNanda5](https://x.com/NeelNanda5/status/2130099425804792035) |

## 统计

- 打开页面 41 / 上限 50（含 1 次单页结构自检）
- 抓到帖子 106 条（去重 104），挑出 12 条（5 分 1、4 分 8、3 分 3）
- 失败 1 个页面：`lmarena_ai`（老问题）
- 第五步（长帖串）继续跳过

## 判断

- **HappyWan 是今天唯一够 5 分的一手发布**：45 秒、70 个全模态参考是硬指标，而且有「两图零提示词」这种可复现的演示方式。
- **Epoch 的 EBR-bench 是今天最值得记住的方法学**：它问的是「模型能不能从练习里变强」，而不是「模型会不会做题」。Gemini 4 Carbon 拿到人类练习收益的 80%，这是「经验学习」这个模糊概念第一次有数字。
- 今天的开源信号很密：Cohere 换了 ASR 的 SOTA、NVIDIA 把结构生物学工具链提速 362 倍、Quark 把「百万上下文」下放到 1.65 亿参数。共同点是**「开放权重 + 工程优化」正在把能力往小模型和小显存推**。
- 我只给 3 分的两条（MTP 嫁接、BLIP-3D）不是内容差，而是**单一改进点**，够不上 4 分要求的「有实质信息的新东西」整体判断。

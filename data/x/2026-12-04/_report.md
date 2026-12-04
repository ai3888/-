# X 上的 AI 前沿 · 2026-12-04

**一句话**：阿里发布 Qwen4-35B-A3B（35B/3B 激活、Apache 2.0、全线 day-0 支持），Google 发 MedGemma 2，Mistral 掏出第一个物理基础模型 Crashtral——今天三个方向各出一个真东西。

## 值得看（12 条）

| 分 | 内容 | 链接 |
|---|---|---|
| 5 | Qwen4-35B-A3B：150B 以下最智能，$0.55/任务，18GB 内存可跑 | [ArtificialAnlys](https://x.com/ArtificialAnlys/status/2128682939198374000) |
| 5 | MedGemma 2：医疗多模态开放模型，可院内私有部署 | [GoogleDeepMind](https://x.com/GoogleDeepMind/status/2128536778009108496) |
| 4 | Crashtral：第一个物理基础模型，几秒预测整车碰撞轨迹 | [MistralAI](https://x.com/MistralAI/status/2128490064321679480) |
| 4 | Mistral 全线加「AI 生成内容」水印与检测 | [MistralAI](https://x.com/MistralAI/status/2128416994567348586) |
| 4 | MiniMax M4 的 78 页技术报告：2.74T/66B、算力受限下扩智能 | [RyanLeeMiniMax](https://x.com/RyanLeeMiniMax/status/2128500515973783558) |
| 4 | Epoch：761 人分辨 AI 图像正确率仅 54% | [EpochAIResearch](https://x.com/EpochAIResearch/status/2128562297329336805) |
| 4 | ShellBench：Astra 首次成功率 66.4%，$0.77/次 | [reach_vb](https://x.com/reach_vb/status/2128544100010078549) |
| 4 | 28 个模型里 7 个用「电报体」推理，4 个只在 Codex 里这样 | [ArtificialAnlys](https://x.com/ArtificialAnlys/status/2128739624462012520) |
| 4 | 彭博：DeepSeek 或因安全顾虑不再全量开源 | [testingcatalog](https://x.com/testingcatalog/status/2128654299207200904) |
| 4 | 降 agent 账单：换 harness 而不是换模型 | [omarsar0](https://x.com/omarsar0/status/2128860130443981000) |
| 4 | Qwen4-35B-A3B 本地量化：18GB 内存、KLD 低 87% | [danielhanchen](https://x.com/danielhanchen/status/2128743179440767058) |
| 3 | Antigravity 的 Computer Use：同时操作多个桌面应用 | [testingcatalog](https://x.com/testingcatalog/status/2128619645397582019) |

## 统计

- 打开页面 41 / 上限 50（含 1 次单页结构自检）
- 抓到帖子 112 条（去重 111），挑出 12 条（5 分 2、4 分 9、3 分 1）
- 失败 1 个页面：`lmarena_ai`（老问题）
- 第五步（长帖串）继续跳过

## 判断

- **今天结构又切回旧版**，所以标准流程正常跑通，不需要兜底。这已经是本周第三次来回切了——我的结论是：每次跑之前先做 1 页自检，按实际结构选路径，比改脚本更划算。
- **Qwen4-35B-A3B 是今天最实在的一条**：3B 激活、Apache 2.0、150B 以下最强、单任务 $0.55，而且 llama.cpp / vLLM / Ollama / MLX 当天全线支持。这说明「开放权重 + 小激活」这条路线在工程上已经非常成熟。
- **两条值得单独盯的信号**：① 彭博说 DeepSeek 可能不再全量开源——如果成真，「中国厂商是开放权重主力」的预期要改；② AA 发现模型会因 harness 不同改用「电报体」推理，这意味着**同一个模型在不同工具里的评测分数不可直接比较**。
- 3 分只给了 Antigravity 的 Computer Use：方向重要，但目前只是早期形态，没有可验证的数字。

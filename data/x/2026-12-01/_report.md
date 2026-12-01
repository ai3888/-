# X 上的 AI 前沿 · 2026-12-01（21:30 例行）

**一句话**：Anthropic 的晶格密码学论文和 Google 的三维哈德威格猜想是今天两个最硬的进展；其余是评测方法论（AA Safety Index）、小模型开源（Olmicro）和端侧量化的实用数据。

## 值得看（12 条）

| 分 | 内容 | 链接 |
|---|---|---|
| 5 | Anthropic 晶格密码学论文：理论上削弱后量子加密根基 | [AnthropicAI](https://x.com/AnthropicAI/status/2127538548119339339) |
| 5 | 三维哈德威格猜想被解决（挂了 70 年） | [GoogleResearch](https://x.com/GoogleResearch/status/2127502796509651115) |
| 4 | AA Safety Index：独立的拒答与抗对抗能力排名 + 企业风险分类法 | [ArtificialAnlys](https://x.com/ArtificialAnlys/status/2127706704251171029) |
| 4 | 600 页预印本：不用 Lean、基于 Alpöge 简化的黎曼假设书面证明 | [ObhishekSaha](https://x.com/ObhishekSaha/status/2127707512757440587) |
| 4 | AI2 开源 Olmicro：五个小模型 + 全程 checkpoint | [allen_ai](https://x.com/allen_ai/status/2127440274473292054) |
| 4 | Step 5：智能 +11 分、成本 -23%、token -53% | [ArtificialAnlys](https://x.com/ArtificialAnlys/status/2127585270392598919) |
| 4 | Clipstral：1.2B 多模态嵌入，定位视频里的那 2 秒 | [MistralAI](https://x.com/MistralAI/status/2127405079850271079) |
| 4 | FAIR：预测整条训练轨迹的缩放定律 | [giffmana](https://x.com/giffmana/status/2127424363368501481) |
| 4 | Inkling-2-Mini 量化：8.4GB 保留 97.9% 准确率 | [oracomputing](https://x.com/oracomputing/status/2127695420914532806) |
| 4 | Qwen-Audio-3.1-Live：全双工实时语音 | [Alibaba_Qwen](https://x.com/Alibaba_Qwen/status/2127335657353969688) |
| 3 | Voxtral Small 24B：开放模型里实体识别第一 | [MistralAI](https://x.com/MistralAI/status/2127701393465311549) |
| 3 | agent 集群：并行 agent 比堆长链更划算，但协调有成本 | [omarsar0](https://x.com/omarsar0/status/2127500300059824341) |

## 统计

- 打开页面 41 / 上限 50（含 1 次单页结构确认，这条是新增的自检步骤）
- 抓到帖子 68 条（去重 75 条含早间批次），挑出 12 条（5 分 2、4 分 8、3 分 2）
- 失败 3 个页面：`lmarena_ai`（老问题）、`deepseek_ai`、`search-3`，都是 `page.evaluate` 15 秒超时
- 第五步（长帖串）继续跳过

## 判断

- **今天跑了两轮**：早上那轮是 11-30 的补跑，这轮才是 12-01 例行。这轮覆盖了同一目录，所以窗口是 11-30 傍晚到 12-01 傍晚。
- 有一条重要内容**掉出了窗口**：Anthropic 推迟旗舰预训练 6 周、上百人转岗做安全（`2127478248405696984`）。它早上还在，今晚已经超出 30 小时，所以不在本次 `_picks.json` 里——如果你在看日报，这条建议手动补进去，它是最近少见的「有代价的安全承诺」。
- 两条 5 分的共同点是**都划清了边界**：密码学那条明说「对现实系统无影响」，数学那条只讲猜想被解决、没往 AI 上硬套。

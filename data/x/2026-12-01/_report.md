# X 上的 AI 前沿 · 2026-12-01

**一句话**：X 把前端结构回滚了、采集恢复正常，今天也刚好是硬货密集的一天——Anthropic 发晶格密码学论文、Google 宣布 70 年的三维哈德威格猜想解决、Anthropic 真把预训练推后 6 周去做安全。

## 值得看（12 条）

| 分 | 内容 | 链接 |
|---|---|---|
| 5 | Anthropic 晶格密码学论文：从理论上削弱后量子加密的根基 | [AnthropicAI](https://x.com/AnthropicAI/status/2127538548119339339) |
| 5 | 三维哈德威格猜想被解决（挂了 70 年） | [GoogleResearch](https://x.com/GoogleResearch/status/2127502796509651115) |
| 4 | AI2 开源 Olmicro：五个小模型 + 全程 checkpoint | [allen_ai](https://x.com/allen_ai/status/2127440274473292054) |
| 4 | Step 5：智能 +11 分、成本 -23%、token 少 53% | [ArtificialAnlys](https://x.com/ArtificialAnlys/status/2127585270392598919) |
| 4 | Qwen-Audio-3.1-Live：全双工实时语音 | [Alibaba_Qwen](https://x.com/Alibaba_Qwen/status/2127335657353969688) |
| 4 | Clipstral：1.2B 的多模态嵌入，开放权重 | [MistralAI](https://x.com/MistralAI/status/2127405079850271079) |
| 4 | FAIR：预测整条训练轨迹的缩放定律 | [giffmana](https://x.com/giffmana/status/2127424363368501481) |
| 4 | Anthropic 推迟旗舰预训练 6 周，百余人转去做安全 | [dotey](https://x.com/dotey/status/2127478248405696984) |
| 4 | Cursor 改名 Grok Build 并从零重写 | [dotey](https://x.com/dotey/status/2127487396484690007) |
| 4 | MemRSI：让 agent 学会管理自己的记忆 | [omarsar0](https://x.com/omarsar0/status/2127411837423751468) |
| 4 | Axiom：广义 Ramanujan–Petersson 猜想的 Lean 证明 | [omarsar0](https://x.com/omarsar0/status/2127467601219719473) |
| 3 | Truss：为「agent 写的软件」设计的一门语言 | [btaylor](https://x.com/btaylor/status/2127403713572806907) |

## 统计

- 抓到帖子 105 条（去重 102），挑出 12 条（5 分 2、4 分 9、3 分 1）
- 失败 1 个页面：`lmarena_ai`（老问题）
- **今天页面总数超了上限**：为确认 X 结构是否恢复，先用兜底方式试了 15 个页面 + 3 次诊断，再加上标准流程的 40 个，合计约 **58 个**，超过 `x_task.md` 写的 50 个上限。原因是先试兜底、后才发现结构已回滚，属于重复打开。

## 判断

- **采集已恢复**：X 把 `data-testid="tweet"` 和 `time[datetime]` 又放回来了（4/4 命中、时间戳正常），所以 `x_extract.js` 不用改。11-26～11-29 那几天的缺口是当时结构切换造成的，补不回来。
- 今天两条 5 分都很重：**密码学那条**的价值在于「会说清楚影响边界」——理论削弱 ≠ 现实可破，官方自己划了线；**哈德威格猜想**是又一个「AI 参与的数学结果」，但帖子里没说是 AI 证的，我只按「数学突破」记。
- 值得单独留意：Anthropic 把预训练推后 6 周、上百人转岗做安全，这是「控制节奏」第一次有可量化的代价，比任何宣言都有说服力。

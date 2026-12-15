# X 上的 AI 前沿 · 2026-12-15

**一句话**：DeepSeek 悄悄发了个「该叫 V4.2」的 V4.1-Flash-1214，OpenAI 则同时做了两件事——推出 Skydive（说到做到的电脑操作）和把「人类理解」写进原则；同一天里「推理 effort 比换模型更重要」被量化了。

## 值得看（12 条）

| 分 | 内容 | 链接 |
|---|---|---|
| 5 | DeepSeek V4.1-Flash-1214：更强的自主性，全端上线 | [deepseek_ai](https://x.com/deepseek_ai/status/2132452693746864478) |
| 4 | OpenAI Skydive：说话/打字，电脑以思考速度动起来 | [OpenAI](https://x.com/OpenAI/status/2132557293476823050) |
| 4 | OpenAI「保持人类理解」原则文件 | [OpenAI](https://x.com/OpenAI/status/2132612939320553826) |
| 4 | OpenAI 不追求完全 RSI，RSI 团队改名 Research Intelligence | [testingcatalog](https://x.com/testingcatalog/status/2132616013602775481) |
| 4 | AA：同一模型只调 effort，智能指数能差 29 分 | [ArtificialAnlys](https://x.com/ArtificialAnlys/status/2132666233858539805) |
| 4 | Epoch：用差基准拼 ECI，Fable 5.2 从 172 掉到 168 | [EpochAIResearch](https://x.com/EpochAIResearch/status/2132617669035876672) |
| 4 | Meta 自动形式化：证明安全属性对每个输入都成立 | [AIatMeta](https://x.com/AIatMeta/status/2132592826097807736) |
| 4 | Fish 开源 Realtime-1 Mini：35B 全双工语音 | [omarsar0](https://x.com/omarsar0/status/2132528882326659455) |
| 4 | Epoch：AI 数据中心中位数要 7 年才到 100MW | [EpochAIResearch](https://x.com/EpochAIResearch/status/2132543678879260974) |
| 4 | DeepSeek V4.1 本地量化：250GB 保留 91.2% | [UnslothAI](https://x.com/UnslothAI/status/2132648900880445531) |
| 4 | CoworkerBench：Astra 6.3 刷新 SOTA | [_jasonwei](https://x.com/_jasonwei/status/2132542209618755962) |
| 3 | Lyria 4 与 Gemini Decision 2 的 ID 出现在配额页 | [testingcatalog](https://x.com/testingcatalog/status/2132723129315168457) |

## 统计

- 打开页面 43 / 上限 50（含自检 + 1 次重试）
- 抓到帖子 87 条（去重 85），挑出 12 条（5 分 1、4 分 10、3 分 1）
- 失败 1 个页面：`lmarena_ai`（老问题）；`OpenAI` 首轮超时，重试后补到 5 条
- 第五步（长帖串）继续跳过

## 判断

- **DeepSeek 这条是「低调发布」的典型**：官方只把它叫 V4.1-Flash-1214 的更新，但 rasbt 说「换别家会叫 V4.2」——不是架构变化，而是 post-training 的跃升（更强的自主性、更快的任务完成）。开放权重阵营里这种「不大张旗鼓、直接上全端」的节奏越来越常见。
- **OpenAI 今天的信息是矛盾的、但值得放在一起看**：一边发布 Skydive 这种「说到做到」的产品，一边把 RSI 团队改名、强调把人类理解放在速度之前。**能力推进和节奏控制同时出现在一家公司**，这在之前很少见。
- **今天最实用的结论来自 AA**：同一个模型只调推理 effort，智能指数能差 29 分——这比「换哪个模型」影响更大，也说明各种榜单把 effort 固定死之后的可比性问题。和昨天 simonw 的鹈鹕测试（xhigh 好、max 反而差）是同一个现象的两面。
- 另外**12-13、12-14 没有触发提醒**，`data/x/` 里这两天是空的；这次的窗口跨了三天。

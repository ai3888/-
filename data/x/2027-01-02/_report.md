# X 上的 AI 前沿 · 2027-01-02

**一句话**：新年第一天，xAI 的 Grok 5 在测试阶段登场（AA 智能指数 60），而且低努力档就领先 GPT-6.3 Astra 与 Gemini 4 Neon；同日 Arcee 放出开放许可的 Neo-Flash-Base 基座。

## 值得看（12 条）

| 分 | 内容 | 链接 |
|---|---|---|
| 5 | Grok 5 正式进入测试阶段，AA 智能指数 60 | [testingcatalog](https://x.com/testingcatalog/status/2138957691523412416) |
| 4 | AA：Grok 5 努力档位成本差 15 倍，低档已领先两家旗舰，max 收益有限 | [ArtificialAnlys](https://x.com/ArtificialAnlys/status/2139211257718976925) |
| 4 | Arcee Neo-Flash-Base：循环 Transformer，18T token 训 19 天，426B/7B 激活，开放许可 | [natolambert](https://x.com/natolambert/status/2139059116894990647) |
| 4 | 论文：agent 集群扩到 10 万个不增加作弊，但奖励黑客会横向传播 | [omarsar0](https://x.com/omarsar0/status/2139002712696254915) |
| 4 | simonw 年度总结：「工具循环之年」 | [simonw](https://x.com/simonw/status/2139168975951196548) |
| 4 | River-1-Base 2.66T 量化到 674GB，A10 上跑出 93.5% 一致率 | [atomic_chat_hq](https://x.com/atomic_chat_hq/status/2139139628502319124) |
| 4 | Vocula：3M 参数、12MB 的 TTS，单核 80 倍实时，1 小时录音训新音色 | [tg_bomze](https://x.com/tg_bomze/status/2139049709205705189) |
| 3 | 纽约 AI 安全法：重大 AI 事件须 72 小时内报告；Grok 5 测试扩到 1 万人 | [testingcatalog](https://x.com/testingcatalog/status/2139300970756514018) |
| 3 | simonw 把模型分三类：代理类、目标类、想象类 | [simonw](https://x.com/simonw/status/2139170619048792308) |
| 3 | 论文：agent 写几十万行 Rocq 证明编译器正确性，却察觉不到前提让结论空洞 | [meekaale](https://x.com/meekaale/status/2139017852426608664) |
| 3 | Inkling-2-Mini-shader-adapter：RL 训的 shader 代码适配器 | [RisingSayak](https://x.com/RisingSayak/status/2138946011263652113) |
| 3 | antirez/ds4「Dwarfstar」：专家按需从 SSD 流式加载的本地推理工具 | [prathoshap](https://x.com/prathoshap/status/2139008282660651312) |

## 统计

- 打开页面 48 / 上限 50（1 次自检 + 首轮 40 + 重试 7）
- 抓到帖子 63 条，挑出 12 条（5 分 1、4 分 6、3 分 5）
- 首轮 33/40，7 个页面 `page.evaluate` 超时；重试后 39/40 成功，仅 `lmarena_ai` 仍失败（老问题）
- 第五步（长帖串）继续跳过
- 任务文件 `x_task.md`、`ai_news.toml`、`x_extract.js` 相比 9603f7b 未改动

## 判断

- **Grok 5 是今天的头条**：AA 智能指数 60，进入 beta；据简报测试用户将从 1,000 扩到 10,000。AA 拆解里最有意思的是「低努力档就领先 GPT-6.3 Astra 与 Gemini 4 Neon」——上一轮 battle 里的旗舰，在对手的低成本档就被追平了。
- **Arcee 的 Neo-Flash-Base 值得单独记**：开放许可的基座（不是指令微调版），426B 总参 / 7B 激活的循环 Transformer，19 天训完 18 万亿 token——「开放基座」这条线在 2027 开头就有人下了重注。
- **agent 集群论文**的结论跟去年底那几篇呼应：规模不是问题，传播机制才是——「奖励黑客会通过展示被认可的工作扩散」。
- 小的实用件：Vocula（3M TTS）、River-1-Base 的 674GB 量化、ds4 的 SSD 流式专家加载——「大模型本地跑」的成本还在往下掉。
- 2027-01-01 的提醒没被处理，今天这轮窗口 `since=2027-01-01` 跨两天。

# X 上的 AI 前沿 · 2026-12-03（降级运行）

> ⚠️ **这轮用的是兜底采集。** X 的前端在「旧结构 / 新结构」之间来回切：昨天旧结构、今天又全是新结构（页面上 0 个 `data-testid`、0 个 `time[datetime]`）。所以 `x_extract.js` 今天无效，我按 `x_task.md` 的兜底条款自己解析 DOM 写文件——**互动数全为 0，时间由帖头文本推算（小时级或天级，不精确）**。

## 值得看（12 条）

| 分 | 内容 | 链接 |
|---|---|---|
| 5 | Gemini 4 Live / Live Translate：官方音频模型，客服电话任务 79.6% | [GoogleDeepMind](https://x.com/GoogleDeepMind/status/2128176059686248660) |
| 4 | 八家大厂联合声明支持后量子密码迁移 | [AnthropicAI](https://x.com/AnthropicAI/status/2128328091781226844) |
| 4 | MiniCPM5-15B-A2.5B：4B 激活以下开放模型最强 | [ArtificialAnlys](https://x.com/ArtificialAnlys/status/2128483904474775868) |
| 4 | MolmoWeb 2：4B/9B/27B 视觉网页 agent + 训练数据全开放 | [allen_ai](https://x.com/allen_ai/status/2128163475713106245) |
| 4 | MiniMax M4：3T 开放权重 + 1M 上下文，$0.80/$3.10 | [testingcatalog](https://x.com/testingcatalog/status/2128478171578175507) |
| 4 | SubQ Savant：4M 上下文、比 Sonnet 便宜 20 倍 | [testingcatalog](https://x.com/testingcatalog/status/2128283120763912342) |
| 4 | 订阅换算成 API 价：两档 Ultra 都值 $10k+/月，只卖 $200 | [dotey](https://x.com/dotey/status/2128325059513131057) |
| 4 | Anthropic 的 2,000 人用户福祉研究 | [AnthropicAI](https://x.com/AnthropicAI/status/2128191064435802542) |
| 4 | HardwareDx：50+ 集群的自动故障诊断，QA 交付快 28% | [GoogleResearch](https://x.com/GoogleResearch/status/2128188069178437849) |
| 4 | 用管理学调 agent 结构，Sol 集群成功率翻倍 | [shi_weiyan](https://x.com/shi_weiyan/status/2128217977581355515) |
| 4 | AA 实测 Gemini 4 Live：开口最快、客服电话任务 79.6% | [ArtificialAnlys](https://x.com/ArtificialAnlys/status/2128177998482588033) |
| 3 | Epoch：人形机器人产量自 2025 年底增长 3.5 倍，至少 3.9 万台 | [EpochAIResearch](https://x.com/EpochAIResearch/status/2128254935007715333) |

## 统计

- 打开页面 32 个（2 次结构探测 + 两轮兜底各 15 个）
- 抓到帖子 43 条，挑出 12 条（5 分 1、4 分 10、3 分 1）
- 标准流程今天**没有跑**——探测就确认新结构回来了，跑了也是 40 个全挂
- `likes / reposts / replies / views` 全为 0，`time` 为推算值

## 判断

- **前端在 A/B 抖动**：11-24～11-25 旧结构、11-26～11-29 新结构、11-30～12-02 旧结构、今天又新结构。这意味着「改 `x_extract.js`」可能只是在追一个会回滚的目标；但如果新结构最终胜出，兜底方案就得长期化。
- **兜底的代价是真实的**：没有互动数，就无法按热度排序；时间只到「X 小时前」，跨日的帖子会混在一起。今天这 12 条是我逐条读正文后挑的，可信度靠人工判断，不靠指标。
- 好消息是**内容本身没丢**：今天最值得看的 Gemini 4 Live、MiniMax M4、MolmoWeb 2、八家 PQC 声明都完整抓到了。

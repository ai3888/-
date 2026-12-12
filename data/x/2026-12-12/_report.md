# X 上的 AI 前沿 · 2026-12-12

**一句话**：GPT-6.3 Astra 发布（8.2 万赞，主打「端到端做出以前做不出的东西」），Google 形式化验证了一个布尔函数分析里的核心猜想；其余是评测与本地训练门槛的继续下探。

## 值得看（12 条）

| 分 | 内容 | 链接 |
|---|---|---|
| 5 | GPT-6.3 Astra：端到端交付，跨工具持续推理 | [OpenAI](https://x.com/OpenAI/status/2131466959531442389) |
| 5 | 对称 q-稳定性猜想在整个锐利区间被形式化验证 | [GoogleResearch](https://x.com/GoogleResearch/status/2131446601986240587) |
| 4 | AA 实测 Astra：智能 64 排第 2，成本约为 Fable 5.2 的 1/4 | [ArtificialAnlys](https://x.com/ArtificialAnlys/status/2131467789378683090) |
| 4 | AA-Robotics 96 分（+17） | [ArtificialAnlys](https://x.com/ArtificialAnlys/status/2131542968603668871) |
| 4 | Meta PSIVal：在模拟世界里朝以周计的目标推进 | [AIatMeta](https://x.com/AIatMeta/status/2131450635992412449) |
| 4 | RobotDLSS：几张照片把仿真渲染成真实感 | [allen_ai](https://x.com/allen_ai/status/2131439881574322401) |
| 4 | Inkling 2 Mini 放出基座模型 | [natolambert](https://x.com/natolambert/status/2131515229968207915) |
| 4 | Unsloth：8GB 显存本地训练 Qwen4 | [UnslothAI](https://x.com/UnslothAI/status/2131392441144205573) |
| 4 | Astra 的 persistent 模式：给目标、跨工具持续推进 | [testingcatalog](https://x.com/testingcatalog/status/2131465448180863449) |
| 4 | Epoch：两家营收月增 10%，2027 或达 1 万亿年化 | [EpochAIResearch](https://x.com/EpochAIResearch/status/2131441255947370688) |
| 4 | HG008：近乎完整的胰腺癌基因组基准，8,000 个新突变 | [GoogleResearch](https://x.com/GoogleResearch/status/2131499203759333407) |
| 3 | 鹈鹕测试：xhigh 好，max 反而更差 | [simonw](https://x.com/simonw/status/2131497608992678109) |

## 统计

- 打开页面 43 / 上限 50（含 1 次单页自检 + 1 次重试）
- 抓到帖子 105 条（去重 102），挑出 12 条（5 分 2、4 分 9、3 分 1）
- 失败 1 个页面：`lmarena_ai`（老问题）；`AnthropicAI` 首轮超时，重试后补到 2 条
- 第五步（长帖串）继续跳过

## 判断

- **GPT-6.3 Astra 是今天绝对的主角**（单帖 8.2 万赞）。它的三个卖点都值得记：端到端交付（视频本身就是产物）、persistent 模式（跨工具持续推理）、以及 AA 实测的成本优势（约为 Fable 5.2 的 1/4）。**模型竞争的焦点正从「分数」转向「单位成本能做完多少事」**。
- **q-稳定性猜想那条是纯数学收获**：在 q ∈ (0,1] 整个区间完成形式化验证，还证明了两个端点的极值唯一性。这类结果不会上热搜，但它「闭合」了一个领域里长期分散的问题。
- **本地训练的门槛继续掉**：Unsloth 在 8GB 显存上训 Qwen4、AI2 用几张照片就能让仿真看起来真实——这两条都在说同一件事：算力不再只属于大厂。
- 「鹈鹕测试」那条给了个反直觉结论：**推理档拉满不一定更好**。这和前几周 AA 发现的「effort 拉满只换来 3 分智能」是一致的。

# X 上的 AI 前沿 · 2026-12-19

**一句话**：Meta 放出 30B 的 Muse Glimmer 1.5（17GB 内存可跑）、Google 推 Gemini Helium；同时 Neel Nanda 辞去 Google 可解释性团队负责人、Anthropic 扩大对「用 Claude 做 AI 研究」的限制——发布与争议同一天。

## 值得看（12 条）

| 分 | 内容 | 链接 |
|---|---|---|
| 5 | Muse Glimmer 1.5：30B 开放权重，17GB 内存可跑，Apache | [AIatMeta](https://x.com/AIatMeta/status/2134035004175028414) |
| 5 | Gemini Helium：速度效率优先，AA 智能 55，全球上线 | [GoogleDeepMind](https://x.com/GoogleDeepMind/status/2133963958016999919) |
| 4 | FlashProve 更新：可证明推理，开销最多降 3 倍 | [AnthropicAI](https://x.com/AnthropicAI/status/2133985631860846733) |
| 4 | Neel Nanda 辞去 Google，称领域未走上解决 AI 安全的轨道 | [NeelNanda5](https://x.com/NeelNanda5/status/2134011578966216936) |
| 4 | SuperSonic：零样本可用的人形机器人基础模型 | [DrJimFan](https://x.com/DrJimFan/status/2134010475092566277) |
| 4 | Anthropic 扩大对「用 Claude 做 AI 研究」的限制，引争议 | [natolambert](https://x.com/natolambert/status/2134261340361445421) |
| 4 | Model Specializer：帮领域专家自主定制基础模型 | [GoogleResearch](https://x.com/GoogleResearch/status/2133971515557458158) |
| 4 | 报告：天真的 agent 集群会让强模型变差 | [omarsar0](https://x.com/omarsar0/status/2133977987771199878) |
| 4 | 剑桥 × Google：单 agent 还是多 agent 的对照实验 | [omarsar0](https://x.com/omarsar0/status/2133944381535387959) |
| 4 | Mercor Safety Index：Muse Spark Open 74.0 最安全开放模型 | [_jasonwei](https://x.com/_jasonwei/status/2133986126922965278) |
| 3 | Metamorphysics：Real2Sim2Real 的 GPU 物理引擎 | [erwincoumans](https://x.com/erwincoumans/status/2134197350797349175) |
| 3 | Mistral 在做主动式 agent「Bytes」 | [testingcatalog](https://x.com/testingcatalog/status/2134287166633382379) |

## 统计

- 打开页面 40 / 上限 50（含 1 次单页结构自检）
- 抓到帖子 60 条，挑出 12 条（5 分 2、4 分 8、3 分 2）
- 失败 7 个页面：`OpenAI`、`ggerganov`、`reach_vb`、`swyx`、`EpochAIResearch`、`ArtificialAnlys`、`lmarena_ai`（全部是 `page.evaluate` 15 秒超时）
- 第五步（长帖串）继续跳过

## 判断

- **今天最扎眼的是 Neel Nanda 的辞职**（单帖 6.1 万赞）：他管了 Google 可解释性团队三年，辞职信说得很直白——「这个领域没有走上按时解决 AI 安全与可解释性的轨道」。这种级别的人公开离职，比任何排行榜都更能反映内部人对进度的判断。
- **同时 Anthropic 在给「用 Claude 做 AI 研究」设限**，natolambert 那条 650 赞的反弹是同一件事的另一面：**一边担心 AI 跑太快，一边又在限制用来研究 AI 的工具**——这个张力年底会越来越明显。
- 产品侧两条 5 分都实在：Muse Glimmer 1.5 是 30B 能在 17GB 内存本地跑、Apache 协议；Gemini Helium 是速度优先的新一档（AA 55 分）。开放权重与闭源旗舰在同一天各出一个。
- **这轮跑得很艰难**：12-19 21:30 启动，进程卡了约 23 小时后才返回，33/40 成功、7 个超时；**12-16～12-18 三天没有数据**（16 号没触发、17 号是 onboarding 卡住、18 号提醒送到时已过时）。

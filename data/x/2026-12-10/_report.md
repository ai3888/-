# X 上的 AI 前沿 · 2026-12-10

**一句话**：阿里用 Qwen-SVG 把多模态生成统一到「纯代码」，Anthropic 提出「预训练数据本身会致偏」的证据，OpenAI 公布了每次问答的能耗账——今天三条都是「换一种做法」而不是「再刷一次榜」。

## 值得看（12 条）

| 分 | 内容 | 链接 |
|---|---|---|
| 5 | Qwen-SVG：视觉/语言/音频统一到纯 SVG 代码 | [Alibaba_Qwen](https://x.com/Alibaba_Qwen/status/2130971078004724007) |
| 5 | Anthropic：预训练数据本身会促成失准，应在预训练就过滤 | [AnthropicAI](https://x.com/AnthropicAI/status/2130790798488994004) |
| 4 | OpenAI 技术报告：一次问答用多少电、多少水、多少碳 | [OpenAI](https://x.com/OpenAI/status/2130769873542205743) |
| 4 | Nano Banana 3 出 SVG：分层矢量、可就地改字 | [GoogleDeepMind](https://x.com/GoogleDeepMind/status/2130701692882534741) |
| 4 | Safety Index 补测：60% 的拒答发生在模型之前（API 层） | [ArtificialAnlys](https://x.com/ArtificialAnlys/status/2130859331679875108) |
| 4 | 马自达 × OpenAI：24 小时试几十种面板形状 | [OpenAI](https://x.com/OpenAI/status/2130698932653363576) |
| 4 | Google AI Ultra 可在 7 个第三方编码工具里用 | [dotey](https://x.com/dotey/status/2130804882898837781) |
| 4 | Familiar-1：27B 全双工语音，附「任意 LLM 转语音」配方 | [omarsar0](https://x.com/omarsar0/status/2130714762329612368) |
| 4 | Nanbeige4.3-3B 技术报告：3B、512K、Apache 2.0 | [nanbeige](https://x.com/nanbeige/status/2130917714227290186) |
| 4 | Qwen4-35B 压到 15.5GB，保留 99.7% 质量 | [oracomputing](https://x.com/oracomputing/status/2130718145732280438) |
| 4 | Google Workspace 推 Minis：个性化/团队 agent | [testingcatalog](https://x.com/testingcatalog/status/2130691083558396118) |
| 3 | GPT-6.3 Astra 痕迹：出现「Persistent」推理档 | [testingcatalog](https://x.com/testingcatalog/status/2130963728703041823) |

## 统计

- 打开页面 41 / 上限 50（含 1 次单页结构自检）
- 抓到帖子 100 条（去重 99），挑出 12 条（5 分 2、4 分 9、3 分 1）
- 失败 1 个页面：`lmarena_ai`（老问题，连续多日 `page.evaluate` 15 秒超时）
- 第五步（长帖串）继续跳过

## 判断

- **Qwen-SVG 是今天最「换思路」的一条**：多模态生成一直卡在「像素和波形怎么对齐」，它的解法是干脆都输出成代码（SVG），让对齐问题消失。这种「换表示形式」的做法比再训一个更大的模型更值得记。
- **Anthropic 那条是今天最重要的安全结论**：如果预训练数据本身就能让模型偏，那「后训练对齐」就只是补救。这个结论如果站得住，会改变整个行业的训练流程。
- **OpenAI 的能耗报告值得表扬的地方是「给了方法学」**：不只是一个数字，而是怎么算的。这类透明度比发布能力更重要，因为它是可被第三方复核的。
- 小模型侧继续在动：Nanbeige 3B（512K 上下文）、Qwen4-35B 压到 15.5GB——「能在消费级硬件上跑」的门槛还在往下走。

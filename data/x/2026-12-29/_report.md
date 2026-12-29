# X 上的 AI 前沿 · 2026-12-29

**一句话**：没有旗舰发布；最实在的是 Unsloth 的新量化让 Qwen4-35B 在 16GB 内存上跑出接近原版的 agent 能力，以及 9B 的 MOBIUS-1 Flash 把循环 Transformer 用在「做决策」上。

## 值得看（12 条）

| 分 | 内容 | 链接 |
|---|---|---|
| 4 | Unsloth Dynamic v3.5：Qwen4 GGUF 在 Terminal Bench 4.1 等居首，16GB 内存可跑 | [UnslothAI](https://x.com/UnslothAI/status/2137572385423606208) |
| 4 | MOBIUS-1 Flash：9B 循环 Transformer，70ms 决策，Decision Bench 93.1% | [XunzhuoLiu](https://x.com/XunzhuoLiu/status/2137520806909673636) |
| 4 | 2026 年 102 个开放权重 LLM 发布盘点：GQA 仍最常用，MLA 在最大模型里上升 | [rasbt](https://x.com/rasbt/status/2137562319932498005) |
| 4 | AWS 论文：验证器发现错误数字时，该报错还是直接给正确答案 | [omarsar0](https://x.com/omarsar0/status/2137583110653169903) |
| 4 | DeepMind 给 Gemini Carbon / Neon 部署密码分析防护，拦破解加密的请求 | [testingcatalog](https://x.com/testingcatalog/status/2137829921372176516) |
| 3 | Kimi K3.2 Flash 上 API：$0.30/百万输入 token | [Kimi_Moonshot](https://x.com/Kimi_Moonshot/status/2137580165806903682) |
| 3 | 影视飓风用 MCP 自动化 AE/Blender 动效；dotey 说这是路径依赖 | [dotey](https://x.com/dotey/status/2137618016510570693) |
| 3 | fchollet：符号学习终将取代梯度式深度学习 | [fchollet](https://x.com/fchollet/status/2137689281598775704) |
| 3 | Qwen4-35B 的 UD3.5 量化：1M 上下文下思考缩短 10–20% | [danielhanchen](https://x.com/danielhanchen/status/2137578441918853318) |
| 3 | FT：OpenAI 预计 2027 年广告收入覆盖全部免费用户成本 | [testingcatalog](https://x.com/testingcatalog/status/2137547265153569203) |
| 3 | Codex Cloud 可直接创建并测试 iPhone/iPad 应用，无需 Xcode | [testingcatalog](https://x.com/testingcatalog/status/2137626853649105145) |
| 3 | Anthropic 年尾「安全」产品为何让多个社区反感（争议，未核实） | [natolambert](https://x.com/natolambert/status/2137528999114916153) |

## 统计

- 打开页面 41 / 上限 50（含 1 次单页结构自检）
- 抓到帖子 68 条，挑出 12 条（5 分 0、4 分 5、3 分 7）
- 失败 1 个页面：`lmarena_ai`（老问题）
- 第五步（长帖串）继续跳过

## 判断

- **今天没有 5 分**：没有旗舰模型或论文的一手发布。最接近的是 MOBIUS-1 Flash（9B、开源、决策基准 93.1% 高于 Claude Sonnet 5）——但它是小模型在单一基准上的声称，放 4 分。
- **最实用的是 Unsloth 的 Qwen4 量化**：16GB 内存、Terminal Bench 4.1 第一、思考长度接近原版——本地跑 agent 的成本又降了一档。
- **DeepMind 给 Gemini 加密码分析防护**这条值得记：厂商开始针对「用模型找加密弱点」做拦截，和 12-06 那份联合声明是一个连续动作。
- 有几条 search-1 的帖子只有图片、正文和引用都抓不到，无法判断内容，直接跳过，没有凭标题去猜。
- **12-27、12-28 没有数据**（提醒没被处理），这次窗口跨了三天。
